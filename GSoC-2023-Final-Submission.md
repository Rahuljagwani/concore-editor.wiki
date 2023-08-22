## Overview
**_Concore_** and **_Concore Editor_** are part of the CONTROL-CORE project which aims to develop a flexible software platform for designing and implementing closed-loop VNS systems. Concore serves as a framework for closed-loop peripheral neuromodulation control systems and concore editor is a React-based frontend tool for concore, which provides an environment to develop these systems and is expected to perform specific concore functions on them.

Initially, all the concore methods such as build, debug, run, etc. were being executed from CLI by a user and the concore editor did not serve the functionality of performing these methods directly from the front end. Therefore, the project integrated concore editor with concore so that in studies developed in concore editor, the specific concore functions can be performed immediately.



### Major Changes
* **Implementation of Concore methods:** This is the main task completed which provided seamless integration of concore and concore editor with the help of customized API calls. (PRs - [#167](https://github.com/ControlCore-Project/concore-editor/pull/167), [#162](https://github.com/ControlCore-Project/concore-editor/pull/162))
* **Implementation of Help for nodes:** To make it easy for the user, a way to create documentation of a particular node is implemented via the concore editor. (PR - [#166](https://github.com/ControlCore-Project/concore-editor/pull/166))
* **Options button implementation:** There are various options provided by the concore to a user on the basis of which concore methods can be executed. (PRs [#80](https://github.com/ControlCore-Project/concore/pull/80), [#81](https://github.com/ControlCore-Project/concore/pull/81), [#173](https://github.com/ControlCore-Project/concore-editor/pull/173), [#94](https://github.com/ControlCore-Project/concore/pull/94))
* **Logs Implementation:** It shows exactly what happens when executing concore functions. (PR [#93](https://github.com/ControlCore-Project/concore/pull/93))
* **Documentation:** User documentation of concore editor. (PRs [#15](https://github.com/ControlCore-Project/documentation/pull/15), [#16](https://github.com/ControlCore-Project/documentation/pull/16), [#20](https://github.com/ControlCore-Project/documentation/pull/20))


### Repository Links
1. Concore Editor - [Link](https://github.com/ControlCore-Project/concore-editor/graphs/contributors)
2. Concore - [Link](https://github.com/ControlCore-Project/concore/graphs/contributors)
3. Concore Documentation - [Repository](https://github.com/ControlCore-Project/documentation/graphs/contributors), [User_Documentation](https://control-core.readthedocs.io/en/latest/concoreeditor.html)
