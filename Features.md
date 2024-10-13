Bridge is a post-compile maven plugin that injects new advanced functionality into the Java language using existing semantics. Currently, we add the following features:
* [**Redirection of constructors, methods, &amp; fields**](#bridges) *with* `@Bridge`
* [**Unsafe native referencing of classes, constructors, methods, &amp; fields**](#invocations) *with* `Invocation`
* [**Unrestricted `goto` execution jumping**](#jumps) *with* `Label` &amp; `Jump`
* [**Automatic multi-release class forking**](#forks) *with* `Invocation.LANGUAGE_LEVEL`
* [**Native unchecked casting, throwing, &amp; handling**](#unchecked) *with* `Unchecked`
* [**Post-compile class hierarchy modification**](#type-adoption) *with* `@Adopt`
* [**Public implementation hiding**](#appending-the-synthetic-modifier) *with* `@Synthetic`
* [**Optional stripping of debug metadata**](#removing-debug-metadata)

*Javadocs for specific code elements discussed on this page can be found [here](https://dev.me1312.net/jenkins/job/Bridge/javadoc/bridge/package-summary.html).*
<br><br>

# Bridges
If you've ever wanted to change something, but couldn't allow yourself to do so for signature-compatibility reasons, then what you needed at that moment was a bridge.
The `@Bridge` annotation allows you to quickly and easily create synthetic redirects for constructors, methods, and fields; with support for automatic type conversion and other advanced options.
<br>

### Fields
```java
@Bridge(name = "oldField")
public Example newField;
```
This is enough to create a simple field bridge.
The main limitation with these is that updating `newField` outside of constructors does <ins>not</ins> also update `oldField`, making them perhaps more suited for use with `final` fields.
<br><br>

```java
@Bridge(returns = OldType.class)
public final NewType field;
```
Also of note is that, unlike standard Java, `@Bridge` will allow you to create multiple fields that share the same name, as long as their types differ.
<br>

### Methods
```java
@Bridge(returns = OldType.class)
public NewType someMethod() {
    // -implementation-
}
```
This is enough to create a simple method bridge.
<br><br>

```java
@Bridge(params = {Object.class, OldType.class})
public void someMethod(Object same, NewType updated, long newParam) {
    // -implementation-
}
```
`@Bridge` can also convert the index, amount, and type of arguments that methods and constructors take in.
The main limitation here is that arguments can <ins>not</ins> be rearranged; they can only be presented in the order in which they were received.
<br><br>

# Invocations
If you've known that you had access to something, but had to use reflection anyway because that something was out of scope, then you could have used an invocation.
Invocations are reflection-like code that get recompiled to native instructions; with support for checked exception handling, automatic type detection, and type conversion.
<br>

### Classes
<table>
<tr><th>Class Literal Invocation</th><th>Resulting Bytecode</th></tr>
<tr><td>

```java
new Invocation("com.example.Example").ofClassLiteral()
```
</td><td>

`LDC`
</td></tr>
<tr><th>Instance-Of Invocation</th><th></th></tr>
<tr><td>

```java
new Invocation(object).ofInstanceOf("com.example.Example")    
```
</td><td>

(*object*)<br>
`INSTANCEOF`
</td></tr>
</table>

This is the same as typing `Example.class` and `(object instanceof Example)`, respectively.
<br>

### Constructors
<table>
<tr><th>Constructor Invocation</th><th>Resulting Bytecode</th></tr>
<tr><td>

```java
new Invocation("com.example.Example").ofConstructor()
        .with(CharSequence.class, "Hello world!")
        .with((int) 1337)
        .invoke()
```
</td><td>

`NEW`<br>
`DUP`<br>
(*arguments &amp; conversions*)<br>
`INVOKESPECIAL`<br>
</td></tr>
<tr><th>Array Constructor Invocation</th><th></th></tr>
<tr><td>

```java
new Invocation("[[Lcom.example.Example;").ofConstructor()    
        .with(6)
        .with(4)
        .invoke()
```
</td><td>

(*array dimension lengths*)<br>
`MULTIANEWARRAY`<br>
</td></tr>
</table>

This is the same as typing `new Example("Hello world!", 1337)` and `new Example[6][4]`, respectively.
<br>


### Methods
<table>
<tr><th>Static Method Invocation</th><th>Resulting Bytecode</th></tr>
<tr><td>

```java
new Invocation("com.example.Example").ofMethod(void.class, "method")
        .with(CharSequence.class, "Hello world!")
        .with((int) 1337)
        .invoke()
```
</td><td>

(*arguments &amp; conversions*)<br>
`INVOKESTATIC`<br>
</td></tr>
<tr><th>Virtual Method Invocation</th><th></th></tr>
<tr><td>

```java
new Invocation("com.example.Example", instance).ofMethod(void.class, "method")    
        .with(CharSequence.class, "Hello world!")
        .with((int) 1337)
        .invoke()
```
</td><td>

(*instance*)<br>
(*conversions*)<br>
(*arguments &amp; conversions*)<br>
`INVOKEVIRTUAL`<br>
</td></tr>
</table>

These are the same as typing `.method("Hello world!", 1337)`.
<br>

### Fields
For the sake of clarity and brevity, this section will omit the virtual variants of these functions &ndash; but, they do exist.<br>
The difference in syntax between the two is the same as in the above section.
<table>
<tr><th>Field Get Invocation</th><th>Resulting Bytecode</th></tr>
<tr><td>

```java
new Invocation("com.example.Example").ofField(Object.class, "field").get()
```
<pre></pre></td><td>

`GETSTATIC`
</td></tr>
<tr><th>Field Get-and-Set Invocation</th><th></th></tr>
<tr><td>

```java
new Invocation("com.example.Example").ofField(Object.class, "field").getAndSet(value)    
```
<pre></pre></td><td>

`GETSTATIC`<br>
(*value*)<br>
(*conversions*)<br>
`PUTSTATIC`
</td></tr>
<tr><th>Field Set Invocation</th><th></th></tr>
<tr><td>

```java
new Invocation("com.example.Example").ofField(Object.class, "field").set(value)
```
<pre></pre></td><td>

(*value*)<br>
`DUP`<br>
(*conversions*)<br>
`PUTSTATIC`
</td></tr>
<tr><th>Field Set-and-Get Invocation</th><th></th></tr>
<tr><td>

```java
new Invocation("com.example.Example").ofField(Object.class, "field").setAndGet(value)    
```
<pre></pre></td><td>

(*value*)<br>
(*conversions*)<br>
`DUP`<br>
`PUTSTATIC`
</td></tr>
</table>

*Potential bytecode output within these sections was provided to illustrate the subtle, but important, differences between these calls.
In reality, individual instructions may be omitted or swapped for more appropriate ones to match the context of the call; providing greater efficiency and compatibility.
For more information about the instructions themselves, see the [Java Virtual Machine Specification](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-6.html).*
<br><br>

# Jumps
The Java Language Standard reserved the keyword `goto` all they way back in 1.0... but then refused to implement it for the sake of readability.
I personally don't even really disagree with that sentiment, but sometimes, you just need it. If you know, you know. So, that functionality ended up here.
`Jump` provides an actual implementation in the absence of, and supplants, the abandoned `goto` keyword.
<br><br>

```java
// in a method somewhere
new Label("example");
// do something
throw new Jump("example");
```
It's that easy to jump to a label... but, the keen-eyed will notice that this example, when left unaltered, creates an infinite loop. With great power, comes great responsibility.
<br><br>

```java
if (condition) throw new Jump("example");
// any code here is skipped when (condition == true)
new Label("example");
// method continues
```
You can jump forwards, backwards, in, and out of `if` statements and loops.
The only restriction is that your `Jump` must be in the same lambda/method as the corresponding `Label`.
<br><br>

# Forks
Multi-release jar files were introduced in Java 9, and they're great for allowing you to maintain the backwards-compatibility that java users know and love,
but, well... having to maintain several versions of the same source files just to make use of modern API functionality makes actually targeting multiple versions a rather painful experience.
Forget about forgetting to update the nth version of a class buried in `META-INF` and let the recompiler fork it for you.
<br><br>

```java
if (Invocation.LANGUAGE_LEVEL >= 9) {
    System.out.println("This statement only appears in Java 9+");
}
```
Like this, you can derive multiple classes with version-specific code from just one source file.
The recompiler will detect, remove, and perform the comparison itself to generate the required forks.
<br><br>

```java
return (Invocation.LANGUAGE_LEVEL > 18)? Objects.toIdentityString(object) : object.toString();
```
This tactic can be used pretty much anywhere a boolean expression is evaluated, and supports all forms of integer constant comparison.
The only restrictions here are that `LANGUAGE_LEVEL` must be the first operand in the expression, and that you may only fork to supported language levels above the one used to compile your class.
<br><br>

# Unchecked
Java supports both checked and unchecked exceptions. This functionality is limited, however, by the fact that you are required to handle all checked exceptions that may occur within your method or add them to your method's signature &ndash; forcing any downstream developer using that method to make the same choice yet again. It's a system designed with good intentions, but it can be annoying at times... which is why we, too, are providing a way around this.
<br><br>

```java
throw new Unchecked(new ExampleException());
```
Yep, you can simply declare any instance of an exception unchecked when you throw. Unlike other solutions, this isn't a wrapper, and there's no method calls required under the hood. It just works.
<br><br>

```java
try {
    // some code that might throw ExampleException
} catch (Unchecked | ExampleException e) {}
```
If re-throwing exceptions isn't your style, then try declaring exceptions unchecked like this, instead. Exceptions listed after your declaration will have their catch blocks removed until the try block itself can be removed from your code, allowing the exceptions within to propagate naturally from where they occurred.
<br><br>

```java
try {
    Unchecked.<ExampleException>check();
    // some code that might throw ExampleException
} catch (ExampleException e) {
    // exception handling
}
```
We also provide a way for you to bring those unchecked checked exceptions back into scope. These, too, will disappear from your code after it compiles, leaving behind only the code with exceptions you want to handle.
<br><br>

```java
// suppose this exists somewhere
LinkedList<Generic<Type<Disaster<?>>>> complex = new LinkedList<>();
// but what you need is this
List<Generic<?>> simple = Unchecked.cast(complex);
```
And, if you find yourself in need of simplified unchecked casting when working with other types, we've got you covered there, too. These leave behind only the code required to make the conversion, which for the above example, is nothing.
<br><br>

# Type Adoption
This is an advanced feature that allows a class to `@Adopt` new parent classes and attributes post-compilation.
You'll likely end up using it alongside `@Bridge` to resolve generic type disputes when extending or implementing classes and interfaces.
<br><br>
```java
@Adopt(parent = SomeClass.class, interfaces = { InterfaceA.class, InterfaceB.class, InterfaceC.class })
public class MergedType {
    // -implementation-
}
```
Naturally, if you fail to implement a method in the end, that method won't work when called.
In addition to that, though, whatever class you choose to extend must have accessible constructors available that are 
exact matches to what may have been specified in your `super()` calls. If you didn't specify `super()`, then that would be the default zero-argument constructor.
<br><br>

# Appending the Synthetic Modifier
Java compilers use the synthetic modifier to mark automatically generated elements that downstream developers don't necessarily need to see.
With the `@Synthetic` annotation, you can do the same for any element. This is then used by IDEs to determine what to show downstream developers.<br><br>
```java
@Synthetic
public static Type sneakyMethod() {
    // -implementation-
}
```
Given its simplicity, this works across classes, constructors, methods, and fields.
It is not recommended to use this with the purpose of achieving "*security through obscurity,*" however, as this will <ins>not</ins> protect you from invocations and reflection.
<br><br>

# Removing Debug Metadata
Last, but not least, this section describes the `flags` section of the plugin configuration.
Specify as little or as many of these as you need to get the output you desire.
As the section title implies, most of these are indeed for managing metacode.
<br><br>
```xml
<configuration>
    <flags>
        <flag>skip-compile</flag>  <!-- disables the recompiler -->
        <flag>force-compile</flag> <!-- recompile even if no changes are detected -->
        <flag>no-debug</flag>      <!-- shorthand for all of the following flags -->
        <flag>no-source</flag>         <!-- shorthand for the following two flags -->
        <flag>no-source-names</flag>   <!-- ==> removes source file names from classes -->
        <flag>no-source-ext</flag>     <!-- ==> removes source file extension data from classes -->
        <flag>no-module-versions</flag><!-- removes module version from module-info.class -->
        <flag>no-named-params</flag>   <!-- removes parameter names in methods -->
        <flag>no-named-locals</flag>   <!-- removes variable names in methods -->
        <flag>no-line-numbers</flag>   <!-- removes line numbers in methods -->
    </flags>
</configuration>
```
<br><br>
<br><br>
