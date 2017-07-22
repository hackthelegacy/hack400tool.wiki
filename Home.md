# Welcome to the hack400tool wiki!

## What is _hack400tool_ suite?
![](https://github.com/hackthelegacy/hack400tool/blob/master/docs/hack400scanner.png)
![](https://github.com/hackthelegacy/hack400tool/blob/master/docs/hack400exploiter.png)
![](https://github.com/hackthelegacy/hack400tool/blob/master/docs/hack400auditor.png)

_hack400tool_ (or actually its core) was initially created in 2010 to boost security assessments on AS/400 systems, that otherwise had to be done by either manual dumps of settings or a number of CL programs that would partly automate the job. This was time costly and required heavy involvement of IT personnel. A decision was made to create a "thick client" that would allow for gathering data externally in a controlled way. Over time, the functionality of the _hack400tool_'s core class, `IBMiConnector`, has grown substantially.

In years 2013-2016 the security research on IBM i APIs together with **[@5up3rUs3r](https://twitter.com/5up3rUs3r)** led to discovery of the password format used by system _QSYRUPWD_ API. Following this discovery, _hack400tool_ has been expanded with hash dump and privilege escalation functionality. The details on that API were presented at DefCon 23 ([presentation](https://media.defcon.org/DEF%20CON%2023/DEF%20CON%2023%20presentations/DEFCON-23-Bart-Kulach-Hack-the-Legacy-IBMi-revealed.pdf) and [video](https://www.youtube.com/watch?v=JsqUZ3xGdLc)). Based on these developments, a plugin for password cracking tool John the Ripper was created and included in the "bleeding jumbo" build ([source code](https://github.com/magnumripper/JohnTheRipper)).

In 2016-2017, _hack400tool_ was enhanced with new functionality based on user feedback, and the GUI received a fresh look. Also the naming has been unified: IBMiScanner became _hack400scanner_, and hack400tool became _hack400exploiter_. The latter change was to avoid confusion between the tool suite and the tool name. Mid 2017 a new tool came to live, _hack400auditor_. In its current (demo) version it is meant to provide assurance on compliance to proven security best practices that have been tested on multiple production systems and are an (enhanced) offspring of IBM's RedBooks. A full, commercial version is in development.

## Bugs, errors and questions

If you encounter any problems running the software, have noticed a bug or have any specific questions related to these tools, feel free to use the [Issues](https://github.com/hackthelegacy/hack400tool/issues) facility or visit [www.hackthelegacy.org](http://www.hackthelegacy.org).
