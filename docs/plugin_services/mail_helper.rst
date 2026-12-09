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

   In Mautic 7, the mail helper uses Symfony Mailer. The legacy SwiftMailer classes and the ``$this->get('mautic.helper.mailer')`` service-locator pattern no longer exist. Inject the ``MailHelper`` service instead.

Sending to an Email entity
**************************

If you have an Email entity of type ``Mautic\EmailBundle\Entity\Email``, pass it to ``setEmail()``. Mautic extracts and sets the subject, body, Assets, and other properties for you:

.. code-block:: php

    <?php

    $mailer = $this->mailHelper->getMailer();
    $mailer->setEmail($email);
    $mailer->addTo($toAddress, $toName);
    $mailer->send(true);

Batch sending with the queue
****************************

Some transports, such as Mandrill, support tokenized Email for multiple recipients. The mail helper exposes this feature through its ``enableQueue()``, ``queue()``, and ``flushQueue()`` functions. When you send the same Email to a batch of Contacts, enable tokenized sending with ``enableQueue()``. Call ``queue()`` after you add each recipient, then send the pending messages with ``flushQueue()`` rather than calling ``send()`` for each recipient.

When the queue reaches the transport's batch limit, ``addTo()`` throws a ``Mautic\EmailBundle\Mailer\Exception\BatchQueueMaxException``. Catch it, flush the queue, then add the recipient again:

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
        $failed = array_column($emailList, 'email');

        // Return, store, or log $failed and $errors so the caller can handle them
        return;
    }

    foreach ($emailList as $email) {
        try {
            $added = $mailer->addTo($email['email'], $email['name']);
        } catch (BatchQueueMaxException) {
            // Queue full, so flush then try again; keep the BCC so later batches still send it
            $mailer->flushQueue(['To', 'Cc']);

            // 'failures' holds the addresses of a failed flush mixed with other entries, such as integer keys, so keep only the queued addresses
            $flushErrors = $mailer->getErrors();
            $failed      = array_merge($failed, array_intersect($pending, $flushErrors['failures'] ?? []));
            $pending     = [];

            // getErrors() clears the errors, so keep each flush's errors
            $errors = array_merge_recursive($errors, $flushErrors);

            $added = $mailer->addTo($email['email'], $email['name']);
        }

        if (!$added) {
            // getErrors() returns the reason and clears it so it doesn't stop the next send
            $errors   = array_merge_recursive($errors, $mailer->getErrors());
            $failed[] = $email['email'];

            continue;
        }

        // Queue the message for this recipient, or send it now if the transport doesn't support tokenized sending
        // QUEUE_RETURN_ERRORS returns the errors of an immediate send, which the default mode clears
        [$queued, $queueErrors] = $mailer->queue(true, MailHelper::QUEUE_RETURN_ERRORS);
        $errors                 = array_merge_recursive($errors, $queueErrors);

        if ($queued) {
            $pending[] = $email['email'];
        } else {
            $failed[] = $email['email'];
        }
    }

    // Flush any remaining queued messages
    $mailer->flushQueue();
    $flushErrors = $mailer->getErrors();
    $failed      = array_merge($failed, array_intersect($pending, $flushErrors['failures'] ?? []));
    $errors      = array_merge_recursive($errors, $flushErrors);

    // Return, store, or log $failed and $errors so the caller can handle them

.. note::

   Queueing only activates when the transport supports tokenized sending. For other transports, ``queue()`` sends each message immediately, so this code works in both cases.

Attachments
***********

Attach files to an Email with ``attachFile()``. To attach a Mautic Asset entity ``Mautic\AssetBundle\Entity\Asset``, use ``attachAsset()``. Mautic attaches the Asset only when the Asset is active. If the Asset has a Category, the Category must also be active. If the Asset has a ``publishUp`` or ``publishDown`` date, the current time must be on or after ``publishUp`` and before ``publishDown``. Otherwise, Mautic sends the Email without the Asset and without an error:

.. code-block:: php

    <?php

    $mailer->attachFile($filePath, $fileName);
    $mailer->attachAsset($asset);

When you set a Contact with ``setLead()``, Mautic records the Asset download against the Email entity, so call ``setEmail()`` before ``attachAsset()``. Without an Email entity, sending the message fails with an error. Call ``setEmail()`` first because it resets the attachments.

Refer to the ``MailHelper`` class for the full list of available functions.
