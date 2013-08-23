### Style Guide
* Follow [PEP 8](http://www.python.org/dev/peps/pep-0008/)
* Lines up to 120 characters
* Indent with 4 spaces

####Naming

* UpperCamelCase classes and settings in the config
* lowerCamelCase variables and methods
* alllowercase modules and packages

### Tests
* We don't have any paid QA engineers. (And generally, no any stuff ;) )
* Already now Enki is quite big.
* Enki is not stable. It changes often. All code changes, including core API.
* Even me (hlamer, the author) do not use all Enki features. It is impossible to test manually all functionality after changes has been made.
* Enki is going to grow quickly. We don't want to be afraid of changes.
* Enki declares **High Quality** on the first page. We are not going to release broken code.

Yes, I know that you don't like writing tests, but it is **MUST**.
First version didn't have any tests. But currently all new and modified code is covered with tests.

###  Other
* Follow [Zero defects metodology](http://www.joelonsoftware.com/articles/fog0000000043.html) (paragraph 5)
* Create screencasts with [Screenkey](https://launchpad.net/screenkey) (not mandatory)
