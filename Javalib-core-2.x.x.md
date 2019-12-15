# New Features

- Supports [kwargs](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#free-keyword-arguments-kwargs) and [named arguments](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#named-argument-syntax-with-dynamic-libraries)
- Injects defined default values with correct types to method call (no need to RobotOverload or putting those to array or list)
- Varargs can be any type, as long as given data is correct type and all varargs have same type. ([Issue](https://github.com/robotframework/JavalibCore/issues/12))

# Technical changes

- Needs Java 8+
- [Remote library](https://github.com/ombre42/jrobotremoteserver) 3.0 is not working with this javalib-core because of type change of returned keyword names. Issue at [here](https://github.com/ombre42/jrobotremoteserver/blob/jrobotremoteserver-3.0/src/main/java/org/robotframework/remoteserver/library/DynamicApiRemoteLibrary.java#L40). Fix is to copy array instead of casting. Fix/PR to that coming.

# Changes needed in libraries using Javalib-core

## Classpathlibrary users

- Library needs to be compiled with `-parameters` option. E.g. with Maven with [parameters-option](https://maven.apache.org/plugins/maven-compiler-plugin/compile-mojo.html#parameters).

## Annotationlibrary users

- Default values are handled now inside javalib-core, so those should be defined with correct types to keyword (not wrap those inside array). E.g. 
```
@ArgumentNames({ "url", "browserName=firefox", "alias=None", "remoteUrl=None", "desiredCapabilities=None",
            "browserOptions=None", "isWebDriverManager=false" })
    public String openBrowser(String url, String... args) {
...
```
->
```
@ArgumentNames({ "url", "browserName=firefox", "alias=None", "remoteUrl=None", "desiredCapabilities=None",
            "browserOptions=None", "isWebDriverManager=false" })
    public String openBrowser(String url, String browserName, String alias, String  remoteUrl, String desiredCapabilities, String browserOptions, boolean isWebDriverManager) {
...
```
- Varargs needs to be marked with prefix `*` to allow javalib-core to construct arguments correctly for reflection call. This includes also default values, if not defining those as defined on previous change. So other possibility for previous fix could be 
```
@ArgumentNames({ "url", "browserName=firefox", "alias=None", "remoteUrl=None", "desiredCapabilities=None",
            "browserOptions=None", "isWebDriverManager=false" })
    public String openBrowser(String url, String... args) {
...
```
->
```
@ArgumentNames({ "url", "*browserName=firefox", "*alias=None", "*remoteUrl=None", "*desiredCapabilities=None",
            "*browserOptions=None", "*isWebDriverManager=false" })
    public String openBrowser(String url, String... args) {
...
```