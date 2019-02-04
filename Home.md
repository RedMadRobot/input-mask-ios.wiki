## Glossary

Throughout this Wiki we use a custom set of terms:

* **text field** — a field with our library's text field listener attached;
* **input** — everything user writes or pastes into the text field; 
* **mask** — a pattern, which defines how to format the input;
* **output** — everything user actually sees inside the text field;
* **extracted value** — a string of valuable characters distilled from the input;
* **complete** or **value completeness** — a boolean flag indicating that the extracted value is complete;
* **compiler** — an internal entity, which translates masks into the state machine graphs.

## Table of Contents

The Wiki contains documentation related to:

* [getting started](https://github.com/RedMadRobot/input-mask-ios/wiki/Quick-Start): throw together a simple project in order to get familiar with the basics, given you've already [installed](https://github.com/RedMadRobot/input-mask-ios/blob/master/README.md#installation) the library;
* [masks](https://github.com/RedMadRobot/input-mask-ios/wiki/0.-Mask): learn about the `Mask` objects;
* [mask syntax](https://github.com/RedMadRobot/input-mask-ios/wiki/1.-Mask-Syntax): learn how to compose your own patterns;