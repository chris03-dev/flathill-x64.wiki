## August 10, 2020
The license used in the prior source code was word-for-word the same software license used by Facebook for their React software. The same license that infamously got Facebook on trouble due to abuse of the contributors' patents. It has since been listed under "Category X" in the ASF 3rd Party License Policy, meaning the previous license made "flathill" incompatible with the Apache 2.0 license.

Fortunately, if you're reading this, the source code of the current repository is now under the Universal Public License, version 1.0. It has the same copyright and patent grants to use the software, and it is approved as a "Category A" license under ASF 3rd Party License Policy.

## August 9, 2020
v0.2.0-alpha has just been released.

Parentheses support in arithmetic parsing was supposed to be the only goal for the release of this version. But it turned out that a lot of changes have been made accompanying it.

Implementing that feature was rather difficult, and the related code felt unstable until it actually works. It also doesn't help that the implementation HAS to be integrated with other unrelated code, instead of being provided its own section. But thanks to the difficulty of trying to figure out how to make the implementation work, and the amount of time debugging the assembly output, issues and potentials for improvement have been discovered in other parts of the source code, sometimes completely unrelated to my goal. This release is the culmination of the phenomenon, and I've been satisfied with the result--

*v0.2.1-alpha exists* 

And now, I just discovered `g++ -s`. I'm still not sure if I regret making a whole release out of this.

## August 7, 2020

v0.1.2-alpha has just been released.

v0.1.0-alpha is supposed to provide the binary when the flathill repository was first released. However, the repository at that moment was not integrated with GitHub Desktop, and more importantly, I, the repository owner, was just getting started at GitHub. I did not know anything about GitHub Desktop, and I did not know about Releases (since I was under the assumption that binary files shouldn't be included in a repository, at all costs).

Thus, software development for the project, for the next few days was performed in a rather uncoordinated, and haphazard manner. As I kept improving the source code, I was pasting the changes to the individual files online. Some file changes did not get pulled in the repository due to human error. Eventually, when the GitHub Desktop was finally installed, the source code didn't even work with the C++ compiler.

Thankfully, since then, I was able to easily pull my file changes to the remote repository. By then, it could be named v0.1.1-alpha, but I decided to hold it off (for some reason), until I could create a function that could find substrings outside quotes. Now it's become v0.1.2-alpha.

Thankfully, my computer still has the v0.1.1-alpha source code (before GitHub Desktop), so its respective binary could be released together with the v0.1.2-alpha. Unfortunately, it's not the case for v01.1.0-alpha.