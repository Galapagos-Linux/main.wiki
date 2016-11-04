The policies in place are largely the same as Gentoo's, but with some special dispensations for our needs. Reading the Gentoo guidelines is necessary to understand our policies.

# Security policy
Security is job #1 at Galapagos. We take security very seriously. Gentoo has a track record of... [not](https://news.ycombinator.com/item?id=12829526).

* ebuilds are to be bumped for fixed security issues and insecure ebuilds masked
* All security issues shall have a Galapagos Security Advisory (GaSA) in the same format as Gentoo's GLSA's
* Upstream are to be notified of any security issues we discover
* Insecure ebuilds masked for security issues are to be removed within 30 days, **no exceptions**

# Abandonware policy
The Gentoo tree has a great deal of abandonware in it. It's time for much of it to go. This reduces QA burden as well as purging packages that simply bloat the tree and are of no use.

* **No upstream, no keeping** - if there is no active upstream for the package (defined as having a release within 2 years AND is not responsive to issues (both conditions must be met), it can't be kept
  * Accelerated removal may occur if upstream announces their demise, and no alternatives are available
  * Exceptions will be made on a case-by-case basis and the packages affected re-evaluated periodically
* Packages are to be masked for 30 days for removal to allow users to transition; any alternatives are to be mentioned
* Packages that have lagged behind for more than 3 versions and have no open bugs in Gentoo or Galapagos are ok to mask and then remove
* Packages obsoleted by another package are to be masked accordingly and a transition plan created by the maintainer

# Shadowing of ebuilds
In the course of Galapagos development, ebuilds will become shadowed by us; that is to say, Gentoo's ebuilds will be overwritten by our modified versions, or removed. The policy is as follows:

* ebuilds added or removed by us and kept by Gentoo are to stay removed unless there is a maintainer willing to step up and it meets the abandonware/security guidelines
* ebuilds modified by us are to prefer our changes upon updates, except at maintainer discretion
* Revision bumps are mandatory for any changes to Gentoo ebuilds; usual Gentoo rules apply otherwise
* Revision bumps are mandatory for EAPI changes (which can potentially change build semantics), USE flag changes, or any other changes to the behaviour of the build (no matter how tiny); when in doubt, just bump it
* The only case where a revision bump is not necessary is for a build fix, if the package has never built before due to an inherent fault in the ebuild