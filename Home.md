# Welcome to the Java Native Interface wiki!

##  What is JNI?
JNI enables programmers to write native methods to handle situations when an application cannot be written entirely in the Java programming language, e.g. when the standard Java class library does not support the platform-specific features or program library. It is also used to modify an existing application (written in another programming language) to be accessible to Java applications. Many of the standard library classes depend on JNI to provide functionality to the developer and the user, e.g. file I/O and sound capabilities. Including performance- and platform-sensitive API implementations in the standard library allows all Java applications to access this functionality in a safe and platform-independent manner. 

## Why do we need native code if Java is an all purpose general programming language?
Even though Java is one of the most powerful language of all time, it still needs to incorporate native language support. Java runs on API calls much similar to other bytecode languages, due to this the language is still slower in comparison to most native languages. So to get native performance in code some part of critical code is written in a native programming language like C and C++.

Secondly, Java is not a system programming language and is limited to its API calls, therefore it makes it harder to deal with hardware specific code and we are not able to take advantage of our OS's specific libraries and its distinct Interface Libraries. Java Native Interface is an attempt to cover these limitations by taking advantage of native language support in Java runtime.

## Step by step guide to incorporating native code in Java 

###  Step 1: Write the Java Code 
```java
class HelloWorld {
    public native void displayHelloWorld();

    static {
        System.loadLibrary("hello");
    }
}
```
**Define a Native Method**

When you write a method in a programming language other than Java, you must include the keyword *native* as part of the method's definition within the Java class. The *native* keyword signals to the Java compiler that the function is a native language function.

```java
public native void displayHelloWorld();
```
**Load the Library**

The native code is compiled as System specific shared library, which is ***.so*** in Linux and ***.dll*** in Windows and load it to the Java class required.
The argument to ```System.loadLibrary``` is the shared library's name.
The following static initializer from the HelloWorld class loads the appropriate library, named ***hello*** which will be displayed as ***libhello.so*** in the Linux filesystem.
```java
static {
    System.loadLibrary("hello");
}
```

### Step 2: Compile the Java Code

Use the Java compiler to compile the Java class created in the previous step.
```shell
$ javac Main.java HelloWorld.Java
``` 

###  Step 3: Create the .h File
In this step, we generate a header file (a .h file) from the HelloWorld Java class. The header file provides a function prototype for the implementation of the native method displayHelloWorld() defined in that class.
```shell
$ javac -h . HelloWorld.java
```
**The Function Definition**

On a closer look in the header file
```c
JNIEXPORT void JNICALL Java_HelloWorld_displayHelloWorld
  (JNIEnv *, jobject);
```
```JNIEXPORT void JNICALL Java_HelloWorld_displayHelloWorld``` is a function that provides the implementation to the native method of the ```HelloWorld``` class.

###  Step 4: Write the Native Method Implementation 
Now we can write the native implementation.
The function that we write must have the same function signature as the one you generated with ```java -h``` into the HelloWorld.h file. The function signature generated for the HelloWorld class's ```displayHelloWorld``` native method looks like this:
```c
#include <jni.h>
#include "HelloWorld.h"
#include <stdio.h>

JNIEXPORT void JNICALL 
Java_HelloWorld_displayHelloWorld(JNIEnv *env, jobject obj) 
{
  printf("Hello world!\n");
  return;
}
```
###  Step 5: Create a Shared Library 
Now we are ready to create the shared library for the function we wrote as an initializer at runtime.
```java
System.loadLibrary("hello");
```
For compiling the C source file into shared library *(.so)* we use ```gcc``` on Linux
```shell
gcc -I /usr/lib/jvm/java-13/include -I /usr/lib/jvm/java-13/include/linux -shared -fPIC -o libhello.so HelloWorldImp.c
```
We specify the include libraries because of libraries that are mentioned in the *HelloWorld.h* header file we generated, as ```#include"jni.h"```

## Whooray! :tada:
Now you can have advantages of native code and functionality of Java at same time.

To run the code simply run the Main class using your jre. Don't forget to specify the java library path.
```shell
$ java -Djava.library.path=. Main
```
![](https://g.redditmedia.com/F2mSqRceNQbYdWhAaTo0xy4uR4QxQlBMRFYAn1xrKK4.gif?w=320&s=b2d1e56e82733371048a7e2b6d61b7f8)

@pompeiifreckles