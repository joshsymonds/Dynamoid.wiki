This gem should be declared **deprecated** officially.

Here are the reasons:

1. NO querying support based on index: It requires key field to be named “id” which is not the case with most of the tables. Issue link: [#132](https://github.com/Veraticus/Dynamoid/issues/132)
1. NO querying support based on Global Secondary Index (GSI): GSI was introduced on AWS SDK v2, whereas dynamoid is using AWS SDK v1. Link: https://github.com/Veraticus/Dynamoid#prerequisities
1. [The latest commit is on Dec 21, 2013](https://github.com/Veraticus/Dynamoid/commits/master) and looks like **no developer** is supporting the gem actively.

_People should better use [**Ruby AWS SDK v2**](https://github.com/aws/aws-sdk-ruby) directly._

Either people will figure out the above issues after ending up using this gem, or developers should...

1. move the dynamoid to AWS SDK v2.
1. Resolve the issues: https://github.com/Veraticus/Dynamoid/issues
