Mail helper
###########

Use ``Mautic\EmailBundle\Helper\MailHelper`` to send Email. The helper runs content through Mautic's event listeners. They replace tokens and process the content the same way as for regular Mautic Emails. Inject the helper and call ``getMailer()`` to get a configurable instance:

.. code-block:: php

    <?php

    use Mautic\EmailBundle\Helper\MailHelper;

    final class ExampleService
    {
        public function __construct(private MailHelper $mailHelper)
        {
        }

        public function sendMail(array $email, string $content): void
        {
            $mailer = $this->mailHelper->getMailer();

            // To address; you can also use setTo(), addCc(), setCc(), addBcc(), or setBcc()
            $mailer->addTo('contact@example.com', 'Example Contact');

            // Set a custom from address; the system settings are used by default
            $mailer->setFrom('sender@example.com', 'Example Sender');

            // Set the subject
            $mailer->setSubject($email['subject']);

            // Set the content
            $mailer->setBody($content);
            $mailer->parsePlainText($content);

            // Send the Email; pass true to dispatch through the event listeners
            if ($mailer->send(true)) {
                // Optionally create a stat to allow a web view, tracking, and so on
                $mailer->createLeadEmailStat();
            } else {
                $errors           = $mailer->getErrors();
                $failedRecipients = $errors['failures'];
            }
        }
    }

Sending batches with token support
**********************************

Some transports support tokenized Emails for multiple recipients. When sending the same Email to many Contacts, enable batch mode with ``enableQueue()`` and send with ``flushQueue()`` in place of ``send()``:

.. code-block:: php

    <?php

    $mailer = $this->mailHelper->getMailer();
    $failed = [];

    $mailer->enableQueue();

    foreach ($emailList as $email) {
        if (!$mailer->addTo($email['email'], $email['name'])) {
            // Clear the errors so they don't stop the next send
            $mailer->clearErrors();

            $failed[] = $email;
        }
    }

    // Flush the pending queue
    if (!$mailer->flushQueue()) {
        $errors = $mailer->getErrors();
        $failed = array_merge($failed, $errors['failures']);
    }

If you're working with an Email entity - ``Mautic\EmailBundle\Entity\Email`` - pass it to ``$mailer->setEmail($email)`` and the helper sets the subject, body, and Assets from it automatically.

Attachments
***********

Attach files with ``attachFile()``, or attach a Mautic Asset - ``Mautic\AssetBundle\Entity\Asset`` - with ``attachAsset()``. Refer to the ``MailHelper`` class for the full list of available methods.
