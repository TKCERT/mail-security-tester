[![Build Status](https://api.travis-ci.org/TKCERT/mail-security-tester.svg?branch=master)](https://travis-ci.org/TKCERT/mail-security-tester)
# Mail Security Testing Framework

A testing framework for mail security and filtering solutions.

**IMPORTANT:** Don't do anything evil with this! Tests of cloud or otherwise hosted solutions should always be approved
by the tested provider. Only use your own test accounts and don't annoy anyone with a load of test mails.

## Installation

The mail security testing framework works with with Python >=3.5. Just pull this repository and go ahead. No further
dependencies are required.

## Usage

The script *mail-tester.py* runs the tests. Read the help message with `./mail-tester.py --help` and check the list of
test and evasion modules with `./mail-tester.py -l` to get an overview about the capabilities and the usage of the
script. Some hints:

* At least the parameters `--smtp-server` and `--to` should be given for a minimal test run.
* All parameters can also be stored in configuration files without the prefix `--`. These configuration files can be
  used by invoking `./mail-tester.py @tester.conf` (configuration contained in *tester.conf*).
* Multiple recipients can be configured with `--to` for testing of different filter configurations.
* Some mail filtering solutions may reject messages after a while. Use `--auto-delay` for automatic throttling of the
  mails. This can be fine-tuned with `--delay-step`, `--delay-max` and `--delay`.
* Some tests (Spam and Malware) require samples. Put these in directories and configure these directories with
  `--spam-folder` and `--malware-folder` parameters. The samples are not included in this repository (and will not be).
  Good places to get malware are [theZoo](https://github.com/ytisf/theZoo), [Das Malwerk](http://dasmalwerk.eu/) or
  other collections. Spam can be exported straight from yout Spam folder, but must be in EML format.
* Blacklists can be supplied with the `--blacklist` parameter and are used as sender addresses.
* The Shellshock and subject XSS test cases should have a valid backconnect domain, where you are able to see any backconnects
  (especially DNS requests). The free [Canary Tokens service](http://canarytokens.org/generate) can be used for this
  purpose. Thanks to [Thinkst](https://thinkst.com/) for providing this awesome service!
* Some neat attachment recognition evasion tricks can be enabled with `--evasion content-disposition`. These were used
  in the past to confuse AV/sandboxing solutions and let them pass malicious mails.
* Don't forget to log the test results with `--log`. Mail filtering providers often reject mails in the SMTP dialog,
  which is reflected in the generated log.
* Test cases can be dumped with `--output` as plain files in a directory, in MBox (`--mbox`) or MailDir (`--maildir`)
  format. This is useful to test mail user agents without sending any mails, to document or review generated test cases.

### Command line examples

```bash
# List all available test classes and evasion modules
./mail-tester.py --list

# Minimal run: all active tests against a tested MX, CSV log
./mail-tester.py -s mx0.example.org -f tester@example.org -t recipient@example.org -L results.csv

# Select a single test class only
./mail-tester.py -s mx0.example.org -t recipient@example.org -i empty

# EICAR attachment test with the Content-Disposition evasion
./mail-tester.py -s mx0.example.org -t recipient@example.org -i eicar -e content_disposition -L av-test.csv

# Throttled run with automatic delay increase on 4xx SMTP errors
./mail-tester.py -s mx0.example.org -t recipient1@example.org -t recipient2@example.org -D -Dm 10

# Dry-Run: dump the generated test cases into a directory instead of sending (a -t is still required)
./mail-tester.py -o testcases/ -i eicar -e content_disposition -t recipient@example.org
```

### Configuration files

All parameters can also be stored in a plain text file, one parameter per line, leading `--` may be omitted. Append options
(`to`, `include-test`, `exclude-test`, `evasion`) are set by repeating the line. No comment lines are supported and file
paths must be absolute, since `~` is not expanded. An example for *tester.conf*:

```
smtp-server mx0.example.org
sender tester@example.org
to recipient1@example.org
to recipient2@example.org
include eicar
evasion content_disposition
auto-delay
delay 0.5
log results.csv
```

Invoke the test runner with the configuration file:

```bash
./mail-tester.py @tester.conf
```

### SMTP authentication

Test runs can be sent through an authenticated relay instead of the tested MTA:

* `--smtp-user` (`-u`): SMTP AUTH user. If given, the tool authenticates after connecting; a password is required then.
* `--smtp-password` (`-P`): SMTP AUTH password. On shared systems prefer `--smtp-password-file` or the environment
  variable `SMTP_PASSWORD`, because command line values are visible in the process list and in the shell history.
* `--smtp-password-file`: Read the password from the first line of the given file (protect the file with `chmod 600`).
  Takes precedence over `--smtp-password`.
* `--smtp-starttls`: Upgrade the plain connection with STARTTLS before authenticating (e. g. port 587).
* `--smtp-ssl`: Implicit TLS/SMTPS on connection with certificate validation, port 465 if no port is given. Mutually
  exclusive with `--smtp-starttls`.

If user and password are set only one-sided, the tool terminates with an error. Password precedence:
`--smtp-password-file` > `--smtp-password` > `SMTP_PASSWORD` environment variable.

Send via a relay with implicit TLS (port 465) and AUTH:

```bash
./mail-tester.py -s relay.example.org:465 --smtp-ssl \
    --smtp-user tester@example.org --smtp-password-file .secrets/smtp.pass \
    -f tester@example.org -t recipient@example.org -i empty -L relay-test.csv
```

Note that mail relays usually only accept the authenticated account's identity as `MAIL FROM`. Sender identity tests
(`sender_spoofing`, `spf`, the homograph tests) must therefore be delivered to the tested MTA directly (unauthenticated,
port 25), not through a relay.

## Development and Extension

### Tests

Own tests can be implemented with a class in one of the iexisting or newly created Python files in the `tests/`
directory. The class must be a subclass of `MailTestBase` located in the module `tests.base` of this project. Newly
implemented tests are discovered automatically when the class variable `active` is set to `True`. Further (if you plan
to contribute tests back to the main repository), the class variables *identifier*, *name* and *description* should be
set appropriately.

The following base classes exist with methods or class variables intended for overriding:

* `MailTestBase`: Test class for generic tests.
  * `generateTestCases()`: Yields test messages. These should be generated with the `MIME*` classes from the Python
    `email.mime.*` packages or with the `Message` class from `email.message` to ensure valid mail messages.
  * `active`: Boolean value if test should be active.
  * `identifier`: Short identifier of the test. This one is used to enable or disable tests in parameters.
  * `name`: Short test title.
  * `description`: Longer test description, should fit within approximately 100 characters.
  * `delivery_sender` and `delivery_recipient`: Boolean values, *False* by default. Normally, the sender and recipients are set in the
    message and the Python SMTP module takes them over from there. Sometimes it is desirable to set them explicitely in
    the SMTP library, which can be configured by setting this values to *True*.
  * `finalizeMessage(msg)`: By default, the base test class sets the *From* and *To* headers accrodingly. This
    behaviour can be overridden if required for the test case.
* `MailAttachmentTestBase`: Test class for attachment test cases. This generates a complete valid mail with a Subject
  and a text part and attaches the test case to it. Derived from `MailTestBase`, therefore the methods/variables from it
  can be overridden here, too.
  * `generateAttachments()`: Yields test cases as (description, attachment) tuples.
  * `subject`: Sets the subject. The place holder `{}` is replaced by the description yielded by
    `generateAttachments()`.
  * `generateTestCases()`: is already overridden with an implementation of the message generation described above, but may be further
    adapted if required.

Setting the subjects of generated messages is highly recommended to be able to recongize the tests in the receiving
inbox.

### Evasions

Evasion classes implement techniques for evading recognition of particular mail properties by mail security solutions.
Currently, a evasion technique that tries to hide attachments from such solutions by intentionally broken
*Content-Disposition* headers is implemented.

#### Implement new Evasions

Evasions are implemented by a factory class pattern. The `DeliveryBase` class instantiaties a factory class derived from
the `BaseEvasionFactory` class. The factory constructor receives a flag that indicates if the evasion is activated. The
evasion factory instance is then passed to the test class and stored in its `evasions` attribute that contains a dict
with the evasion identifiers as keys. Inside the test, a evasion class (based on `EvasionBase`) is instantiated with
`getEvasionGenerator()`. The constructor parameter are defined individually per evasion technique.

The following base classes are used to implement evasions:

* `BaseEvasionFactory`: Evasion factories must be based on this class. Usually, only the following class variables
  should be set:
  * `active`: Set to *True* if the evasion should be active.
  * `identifier`: Short identifier of the evasion module used for enabling it in the test configuration.
  * `name`: Short title of the evasion technique.
  * `description`: Longer description of the evasion technique. Should fit in approximately 100 characters.
  * `generator_evasion`: Evasion class that is instantiated if the evasion is enabled.
  * `generator_default`: Evasion class that is instantiated if the evasion is disabled.
* `BaseEvasion`: Implementation of evasions must be a subclass of this base class. The following method must be
  overridden:
  * `__init__()`: Should instantiate the class with the base message or attachment that should be manipulated with
    evasion techniques.
  * `generate()`: Apply the evasion technique to the object passed to the constructor and yield it to the caller as
    (description, object with evasion applied) tuple.

Generally, the evasion class should yield all evasion variants and pass the default as dedicated test case, while the
default evasion classes only pass the given object or create the required data structures, like headers.

#### Using Evasion Techniques in Test Cases

Evasion techniques are used in test cases where they are applicable. E.g. if an evasion technique manipulates the header
of a mail or attachment, the following steps have to be implemented:

1. Generate the base object (mail or attachment) without consideration of the evasion.
2. Instantiate the appropriate evasion class by utilization of the evasion factory instance from `self.evasions`, e.g.:
   `evasion_items = self.evasions["evasion_identifier"].getEvasionGenerator(message)`
3. Iterate over the generator and yield the test cases:
```
for evasion_item in evasion_items:
    yield evasion_item
```

#### Usage of the Content Disposition Evasion Technique

The content disposition evasion technique is already implemented in the framework and should be used for all test cases
that target on the recognition of malicious attachments. The constructor receives an attachment and the intended file
name. The evasion class then yields (evasion name, attachment with applied evasion technique) tuples that can directly
be yielded by the tests `generateAttachments()` method.
