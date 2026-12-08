Mail helper
###########

Use the mail helper to send Email through Mautic's mailer, passing the content through the event listeners that replace tokens and manipulate it. Inject ``Mautic\EmailBundle\Helper\MailHelper`` into your service, then call ``getMailer()`` to get a reset instance to work with:

.. code-block:: php

    <?php

    use Mautic\EmailBundle\Helper\MailHelper;
    use Mautic\LeadBundle\Entity\Lead;

    final class ExampleService
    {
        public function __construct(private MailHelper $mailHelper)
        {
        }

        public function sendMail(string $toAddress, string $toName, string $subject, string $content, Lead $lead): void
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

            // Optional Contact tracking
            $mailer->setLead($lead);
            $mailer->setIdHash();

            // Pass true to dispatch through the event listeners that replace tokens
            if ($mailer->send(true)) {
                // Optionally create a stat to allow a web view, tracking, and so on
                $mailer->createEmailStat();
            } else {
                // 'failures' lists the rejected addresses; other entries are error messages
                $errors           = $mailer->getErrors();
                $failedRecipients = $errors['failures'] ?? [];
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

    use Mautic\EmailBundle\Mailer\Exception\BatchQueueMaxException;

    $mailer = $this->mailHelper->getMailer();
    $failed = [];

    // getMailer() resets the subject and body, so set the content after it
    $mailer->enableQueue();
    $mailer->setEmail($emailEntity);

    foreach ($emailList as $email) {
        try {
            $added = $mailer->addTo($email['email'], $email['name']);
        } catch (BatchQueueMaxException) {
            // Queue full, so flush then try again
            if (!$mailer->flushQueue()) {
                $errors = $mailer->getErrors();
                $failed = array_merge($failed, $errors['failures'] ?? []);
            }

            $added = $mailer->addTo($email['email'], $email['name']);
        }

        if (!$added) {
            // Clear the errors so they don't stop the next send
            $mailer->clearErrors();
            $failed[] = $email['email'];

            continue;
        }

        // Queue the message for this recipient, or send it now if the transport doesn't support tokenized sending
        if (!$mailer->queue(true)) {
            $failed[] = $email['email'];
        }
    }

    // Flush any remaining queued messages
    if (!$mailer->flushQueue()) {
        $errors = $mailer->getErrors();
        $failed = array_merge($failed, $errors['failures'] ?? []);
    }

.. note::

   Queueing only activates when the transport supports tokenized sending. For other transports, ``queue()`` sends each message immediately, so this code works in both cases.

Attachments
***********

Attach files to an Email with ``attachFile()``. To attach a Mautic Asset entity ``Mautic\AssetBundle\Entity\Asset``, use ``attachAsset()``:

.. code-block:: php

    <?php

    $mailer->attachFile($filePath, $fileName);
    $mailer->attachAsset($asset);

Refer to the ``MailHelper`` class for the full list of available functions.
