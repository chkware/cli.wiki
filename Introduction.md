Welcome to the **chkware** wiki!

**Chkware** is a self-hosting tool to test your REST-like apis.

It is available as a command-line application. Checkware provide a [YAML](https://yaml.org/)-based [DSL](https://en.wikipedia.org/wiki/Domain-specific_language), that you will use to define some structured configurations to be used for following purpose:

- Create reusable offline http request specification. [pre-released]
- Create reusable test specifications. [TBD]
- Create reusable test flows. [TBD]
- Create reusable variable files to manage global and scopped data. [TBD]


### Motivation

In today's world, API is one of the key fuels that drive innovation. Recent technology movement are going to a fluid internet direction, where *vendor_A* have one API, *vendor_B* is another API provider, while we are the consumers (e-commerce, fin-tech) of those vendor APIs. We use those APIs to host our contents based on those APIs. May be we are *vendor_U* hosting more complex APIs on top of those. So, with the upcoming complexity of integration we need better tooling for APIs.
 
API automation is, and will play a more key role in this realm. The benefits of API automation is while clearly visible, however the complexity to create and maintain automated test cases are clearly visible. No way it's quick to get started, or pick up without further education on corresponding programming language knowledge that was used to develop it. API testing tools are costly as well, in-term of licensing, setup and maintenance.
 
For these very reasons, the solutions are less scaling. With additional business knowledge (that is ever growing) required to start and maintain test, you also need:
 
1) specific programming language knowledge, so it is not easy to jump-in quick
2) added complexity of maintaining supporting software stack, so there are side-effects
3) also, maintaining a test code based is more complex if you don't design good in early days
 
So, clearly enough I think this situation needs to be improved. This is my motivation.


### For whom

The focused users for this project is everyone involved in a project, given they have some testing basic. Regardless of programming knowledge it should be very easy to learn and use. In pactical cases, software testers / QAs, developers, PM/POs, are the people should be able to use it rigorously.


After installation you will have a command named `chk` to work with.
, and save them as `.chk` files