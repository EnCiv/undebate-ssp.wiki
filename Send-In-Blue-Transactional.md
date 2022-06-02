/app/lib/send-in-blue-transactional
This module is used to send transactional emails, and to manage those templates.


Templates are placed in /assets/email-templates
Templates are html files, with `{{ variables }}` that are replaced by data when the message is sent.

Two Environment Variables need to be set in your .bashrc file:
```
export SENDINBLUE_API_KEY='xkeysib-axxxxxxxxxx'
export SENDINBLUE_DEFAULT_FROM_EMAIL='your@email.com'
```

# Testing
The environment variables must be set for these tests to run. Otherwise they will be skipped without error. A side effect of running this test is that the `jest-test` template will be created in the SENDINGBLUE account, and if it is already there, it will be deleted and a new on created.  The Sendinblue templateId will always be incremented. (when a template is deleted, it's template id can never be reused).
```
npm run test app/lib/__tests__/send-in-blue-transactional.js 
```

