# Rules

The Authenticode Linter uses rules to lint the binary. Each rule is independent from one another. Meaning that two rules may fail for the same reason, such as the binary not being signed in the first place.

A rule has a unique identifier called a Rule ID. The rule ID is used to identify a rule based on the output of the linter, or to [[suppress|Command-Line-Options#-suppress]] rules that should not be run. A rule ID is always a 5 digit number.

# Rules

* [[10000 - Primary SHA1|Rule-10000]]
* [[10001 - SHA2 Signed|Rule-10001]]
* [[10002 - No Weak File Digests|Rule-10002]]
* [[10003 - Timestamped Rule|Rule-10003]]
* [[10004 - Publisher Information Rule|Rule-10004]]
* [[10005 - Publisher Information URL HTTPS Rule|Rule-10005]]