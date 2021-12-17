# TA-log4shellregex

Log4Shell Regex Technology Add-On for Splunk

From Karan Lyon's https://gist.github.com/karanlyons/8635587fd4fa5ddb4071cc44bb497ab6 I've produced a custom search command for detecting log4j exploitation attempts.

---

### OVERVIEW

- Release notes
- Support and resources

### INSTALLATION AND CONFIGURATION

- Requirements
- Installation
- Configuration

### USAGE

---

### OVERVIEW

#### Release notes

##### About this release

Version 0.0.1 of TA-log4shellregex is compatible with:

| Splunk Enterprise versions | 8.1+ |
| --- | --- |
| Platforms | Platform independent |
| Lookup file changes | None |

##### Fixed issues

- None

##### Known issues

- None

#### Support and resources

Please post questions at <https://answers.splunk.com>, however this app is provided as is with no warranty, implied or otherwise; please see the LICENSE document for more information. Feedback about possible improvements and good news stories of how this app has helped your organisation are most welcome.

## INSTALLATION AND CONFIGURATION

### Requirements

#### Hardware requirements

- None

#### Software requirements

To function properly, TA-log4shellregex requires the following software:

- Splunk Enterprise 8.1+

### Installation

Simply install this app on your search head/s and restart Splunk.

### Configuration

No configuration is required.

## Usage

Just pipe search results to the `log4shellregex` command, specifying the field it should look at.

Here's a trivial example:

    index=* sourcetype=log4
    | log4shellregex _raw
    | where isnotnull(log4shellregex)

Examine the 'log4shellregex' field in the results. Note: using a field more specific than _raw is going to yield better results.

For more thorough detection use:

    ... | log4shellregex test=thorough <fieldname>