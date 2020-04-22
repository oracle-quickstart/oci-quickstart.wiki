## Overview [Work In Progress]

This is a brief write-up on how to test changes in the [oci-quickstart](https://github.com/oracle-quickstart/oci-quickstart) using a another repo which implements the oci-quickstart action.

This tutorial uses [h2o repository](https://github.com/oracle-quickstart/oci-h2o) as an example. But any repo with implements the oci-quickstart actions would be suitable.

## The Quick and Easy Way (but not clean)

By far the easiest way to test changes in the [oci-quickstart](https://github.com/oracle-quickstart/oci-quickstart) repository is to simply commit an inconsequential change to the repo that implements the oci-quickstart actions. This is typically done by adding a space to README or LICENSE file and then checking in the change, which can be done entirely within the web browser. For example, here is a case where I commit a space to the LICENSE file:

https://github.com/oracle-quickstart/oci-h2o/commit/f6a4cbaa04ba8c771c094d060ffa5f025b277aa8

And the resulting actions were successful:

https://github.com/oracle-quickstart/oci-h2o/runs/606340708?check_suite_focus=true

## The More Complicated Way (but cleaner)

Its possible to image a scenario where a more complicated change or feature 
