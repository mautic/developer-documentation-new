Mail helper
###########

Use the mail helper to send Email through Mautic's mailer, passing the content through the event listeners that replace tokens and manipulate it. Inject ``Mautic\EmailBundle\Helper\MailHelper`` into your service, then call ``getMailer()`` to get a reset instance to work with:

.. code-block:: php

    <?php

    use Mautic\EmailBundle\Helper\MailHelper;

    final class ExampleService
    {
        public function __construct(private MailHelper $mailHelper)
        {
        }

        public function sendMail(string $toAddress, string $toName, string $subject, string $content, array $lead): void
        {
            $mailer = $this->mailHelper->getMailer();

            // Recipients; you can also use setTo(), addCc(), setCc(), addBcc(), or setBcc()
            $mailer->addTo($toAddress, $toName);

            // Set a custom sender; Mautic uses the system settings by default
            $mailer->setFrom('sender@example.com', 'Sender Name');

            $mailer->setSubject($subject);

            // Set the content and parse the plain text version from the HTML
            $mailer->setBody($content);
            $mailer->parsePlainText($content);

            // Optional Contact tracking; pass the Contact as an array with at least 'id' and 'email' keys
            // Without a Contact, Mautic leaves Contact field tokens such as {contactfield=firstname} as written
            $mailer->setLead($lead);
            $mailer->setIdHash();

            // Pass true to dispatch through the event listeners that replace tokens
            if ($mailer->send(true)) {
                // Optionally create a stat to allow a web view, tracking, and so on
                $mailer->createEmailStat();
            } else {
                // Log or report the error messages
                $errors = $mailer->getErrors();
            }
        }
    }

.. note::

   The mail helper uses Symfony Mailer. ``MailHelper`` is a ``final`` class, so you can't extend it. Inject it into your service instead.

Sending to an Email entity
**************************

If you have an Email entity of type ``Mautic\EmailBundle\Entity\Email``, pass it to ``setEmail()``. Mautic extracts and sets the subject, body, Assets, and other properties for you.

Set a Contact with ``setLead()`` too. An Email entity always has Dynamic Content, and the listener that replaces its tokens needs a Contact. Without one, ``send(true)`` throws a ``TypeError``:

.. code-block:: php

    <?php

    $mailer = $this->mailHelper->getMailer();
    $mailer->setEmail($email);
    $mailer->addTo($toAddress, $toName);

    // Pass the Contact as an array with at least 'id' and 'email' keys
    $mailer->setLead($lead);
    $mailer->setIdHash();

    $mailer->send(true);

Batch sending with the queue
****************************

With tokenized sending, Mautic hands the transport one message for a batch of recipients, along with each recipient's tokens. Tokenized sending needs a transport that implements ``Mautic\EmailBundle\Mailer\Transport\TokenTransportInterface``. Mautic turns it off when the ``smime_signing_enabled`` configuration parameter turns on message signing.

The mail helper exposes tokenized sending through its ``enableQueue()``, ``queue()``, and ``flushQueue()`` functions. When you send the same Email to a batch of Contacts, call ``enableQueue()``. For each recipient, set the Contact with ``setLead()`` and ``setIdHash()``, add the recipient, call ``queue()``, and create the stat with ``createEmailStat()``. Then send the pending messages with ``flushQueue()`` rather than calling ``send()`` for each recipient. Mautic fills Contact field tokens from the Contact and links the stat to it. Without ``setLead()``, ``queue(true)`` throws a ``TypeError`` for an Email entity, as it does for ``send(true)``. Without ``setIdHash()``, the Email has no tracking hash, and ``createEmailStat()`` creates a stat with an empty hash. Without ``createEmailStat()``, Mautic records no stat.

When the queue reaches the transport's batch limit, ``addTo()`` throws a ``Mautic\EmailBundle\Mailer\Exception\BatchQueueMaxException``. Catch it, flush the queue, then add the recipient again.

A batch holds each Email address once. The queue stores each recipient's tokens and tracking data by Email address. If you queue a Contact with an address the batch already holds, that Contact's data replaces the earlier Contact's data. Only the later Contact receives the Email, although both Contacts have a stat. Contacts can share an address when the Email field isn't a unique identifier. To send each of them their own Email, flush the queue before you queue an address the batch already holds. Compare addresses case-insensitively, as Email providers do. The following example flushes the queue when the batch is full and before it queues a repeated address:

.. code-block:: php

    <?php

    use Mautic\EmailBundle\Helper\MailHelper;
    use Mautic\EmailBundle\Mailer\Exception\BatchQueueMaxException;

    $mailer  = $this->mailHelper->getMailer();
    $failed  = [];
    $pending = [];
    $errors  = [];

    // getMailer() resets the subject and body, so set the content after it
    $mailer->enableQueue();

    // setEmail() returns false if the Email has invalid settings, such as a bad BCC address
    if (!$mailer->setEmail($emailEntity)) {
        // Fail every recipient without queueing any
        $errors = $mailer->getErrors();
        $failed = array_column($contacts, 'email');

        // Return, store, or log $failed and $errors so the caller can handle them
        return;
    }

    // Send the queued batch, keeping the BCC so later batches still send it
    $flushBatch = function () use ($mailer, &$failed, &$pending, &$errors): void {
        $mailer->flushQueue(['To', 'Cc']);

        // 'failures' holds the addresses of a failed flush mixed with other entries, such as integer keys, so keep only the queued addresses
        $flushErrors = $mailer->getErrors();
        $failed      = array_merge($failed, array_intersect($pending, $flushErrors['failures'] ?? []));
        $pending     = [];

        // getErrors() clears the errors, so keep each flush's errors
        $errors = array_merge_recursive($errors, $flushErrors);
    };

    // Each Contact is an array with at least 'id' and 'email' keys, plus the fields its tokens use
    foreach ($contacts as $contact) {
        // The batch already holds this address, so send it before queueing the address again
        if (in_array(strtolower($contact['email']), array_map('strtolower', $pending), true)) {
            $flushBatch();
        }

        // Set the Contact for tokens, tracking, and the stat; setIdHash() generates a tracking hash
        $mailer->setLead($contact);
        $mailer->setIdHash();

        $name = trim(($contact['firstname'] ?? '').' '.($contact['lastname'] ?? ''));

        try {
            $added = $mailer->addTo($contact['email'], $name);
        } catch (BatchQueueMaxException) {
            // Queue full, so flush then try again
            $flushBatch();

            $added = $mailer->addTo($contact['email'], $name);
        }

        if (!$added) {
            // getErrors() returns the reason and clears it so it doesn't stop the next send
            $errors   = array_merge_recursive($errors, $mailer->getErrors());
            $failed[] = $contact['email'];

            continue;
        }

        // Queue the message for this recipient, or send it now if the transport doesn't support tokenized sending
        // QUEUE_RETURN_ERRORS returns the errors of an immediate send, which the default mode clears
        [$queued, $queueErrors] = $mailer->queue(true, MailHelper::QUEUE_RETURN_ERRORS);
        $errors                 = array_merge_recursive($errors, $queueErrors);

        if ($queued) {
            // Create the stat for a web view, tracking, and so on
            // If a later flush fails this address, its stat remains, so handle it along with $failed
            $mailer->createEmailStat();
            $pending[] = $contact['email'];
        } else {
            $failed[] = $contact['email'];
        }
    }

    // Flush any remaining queued messages
    $mailer->flushQueue();
    $flushErrors = $mailer->getErrors();
    $failed      = array_merge($failed, array_intersect($pending, $flushErrors['failures'] ?? []));
    $errors      = array_merge_recursive($errors, $flushErrors);

    // Return, store, or log $failed and $errors so the caller can handle them

.. note::

   When tokenized sending isn't available, ``enableQueue()`` has no effect and ``queue()`` sends each message immediately, so this code works in both cases.

Attachments
***********

Attach files to an Email with ``attachFile()``. To attach a Mautic Asset entity ``Mautic\AssetBundle\Entity\Asset``, use ``attachAsset()``. Mautic attaches the Asset only when the Asset is active. If the Asset has a Category, the Category must also be active. If the Asset has a ``publishUp`` or ``publishDown`` date, the current time must be on or after ``publishUp`` and before ``publishDown``. Otherwise, Mautic sends the Email without the Asset and without an error:

.. code-block:: php

    <?php

    $mailer->attachFile($filePath, $fileName);
    $mailer->attachAsset($asset);

Call ``setEmail()`` before ``attachAsset()``. ``setEmail()`` replaces any Assets added with ``attachAsset()`` with the Email entity's own Asset attachments. Files added with ``attachFile()`` stay attached.

When you set a Contact with ``setLead()``, Mautic records each Asset it sends against the Email entity, so ``attachAsset()`` needs one. Without an Email entity, ``send()`` throws an ``Error``: 'Call to a member function getId() on null'.

After a successful send, Mautic adds the send to the Asset's download counts. It writes a download record with the Contact and the Email only during a web request. A command such as a Cron job writes no record. The record doesn't store the Asset.

For the full list of available methods, see the :xref:`MailHelper class 8.x` source code.
