As you can see, Version 2.0 is publicly available as an __alpha__. This is not only a matter of _stability_, but it means that the **API** is subject to change until it is promoted beyond pre-release status.

From a git repository perspective, 2.0 alpha lives in the `master` branch, while the latest stable branch can be found in the [stable-1.9.71.2](https://github.com/gsscoder/commandline/tree/stable-1.9.71.2) branch; previous versions are tagged).

Public branches may exist as part of development, but are normally of collaborator's interest only.

I recommend you refer to [unit tests](https://github.com/gsscoder/commandline/blob/master/src/CommandLine.Tests/Unit/ParserTests.cs) of the ``Parser`` class to get started.

## Get it
I recommend cloning the repository since I will not push the alpha branch to NuGet very often. Each time I publish the alpha, I'll warn [Twitter followers](https://twitter.com/gsscoder).

![Install-Package CommandLineParser -Pre](https://raw.githubusercontent.com/gsscoder/commandline/master/art/CommandLinePreRelNuGet.png)

I will sometimes hold off on listing the latest alpha versions on NuGet that I mention in tweets, so take note of the version and install it via the Package Manager Console. For example, to install 2.0.9-alpha:

```
PM> Install-Package CommandLineParser -Version 2.0.9-alpha
```

## Overview
The library doesn't depend on any other assembly. The reference to `FSharp.Core.dll` is needed only at _compile time_ and required _runtime_ only from **F#** projects (that contain such dependency by default).

Parser is activated from `Parser` class defined in `CommandLine` namespace. I suggest you to use the pre-configured default singleton and build the instance on your own only when really required.
```csharp
using CommandLine;

// (1) default singleton
var result = Parser.Default.ParseArguments<Options>(args);

// (2) build and configure instance
var parser = new Parser(with => with.EnableDashDash = true);
var result = parser.ParseArguments<Options(args)
```

In the latter case the `Parser(Action<ParserSettings>)` constructor was called to configure the parser via the `ParserSettings` instance.

The `CommandLine.Text` namespace contains everything you need to create an user friendly help screen. This is done in a completely automatic manner, if `ParserSettings.HelpWriter` is set.

For example, the default instance `Parser.Default` initializes with `ParserSettings.HelpWriter` to `Console.Error`.

Anyway you're not forced to use these features and you can take advantage and customize these behaviours to the degree you like.
 
## Options
Version 2.0 uses only two attributes to describe option syntax, ``Option`` and ``Value``·

``Option`` works much like in previous version but it can be applied to scalar or sequence value (``IEnumerable<T>``).

When applied to sequences you can define also ``Min`` and ``Max`` properties to define a range of values.

``Value`` resembles previous ``ValueOption`` and ``ValueList``. Like new ``Option`` attribute can be applied to sequences and now supports ``Required`` property too.

## [Value] attribute

Values are partitioned using index. Let's see an example:
```csharp
class Options {
  [Value(0)]
  public int IntValue { get; set; }

  [Value(1, Min=1, Max=3)]
  public IEnumerable<string> StringSeq { get; set; }

  [Value(2)]
  public DoubleValue { get; set; }
}
```

As long as you supply values they will be set to corresponding properties:
```bash
$ app 10 str1 str2 str3 1.1
```

If you omit ``Min`` and ``Max`` constraint, all available values will be captured by the sequence. So there's no sense to define ``Value`` attribute with higher index after a sequence value that lack a range constraint:
```csharp
class Options {
  [Value(0)]
  public int IntValue { get; set; }

  [Value(1)]
  public IEnumerable<string> StringSeq { get; set; }

  // all values captured by previous specifications,
  // this property will never receive a value
  [Value(2)]
  public DoubleValue { get; set; }
}
```

## [Option] attribute

Omitting option name is perfectly legal. In this case the long name will be inferred from identifier name.
```csharp
class Options {
  [Option]
  public bool Version { get; set; }
}
```
This allows:
```bash
$ app --version
```

``Option`` attribute supports also a ``Separator`` property to mimic previous ``OptionList`` behavior when applied to sequences.
```csharp
class Options {
  [Option('t', Separator=':')]
  public IEnumerable<string> Types { get; set; }
}
```
This allows:
```bash
$ app -t int:long:string
```

## Capturing sequences

As said you can apply both attributes to `IEnumerable<T>` (where `T` is a CLR built-in datatype, like `string`, `int`, etc).

You can also specify also a `Min` constraint or a `Max` constraint alone: this means you only want check for minimum or maximum number of elements. Breaking a constraint will cause parsing to fail.

Also if you can overlay `Min=1` with `Required=true`, there's no sense in doing so, since the parser will check `Required` before the `Min` constraint. In this case you should favor `Min=1`.
Also `Min=1, Max=1` should be avoided (even if perfectly legal) in favor of `Required=true`. 

## Parsing
Parsing is easy as writing one line of code:
```csharp
var result = Parser.Default.ParseArguments<Options>(args);
```

This is a basic scenario (without verbs); here we're using the default pre-built instance to parse input arguments using rules engraved in ``Options`` type (as described above).

The ``result`` variable (here defined used implicit typing) is of type ``ParserResult<T>`` or better ``ParserResult<Options>`` in this specific case.

If **parsing succeed**, you'll get a the derived ``Parsed<T>`` type that exposes an instance of ``T`` through its ``Value`` property.

If **parsing fails**, you'll get a derived ``NotParsed<T>`` type with errors present in ``Errors`` sequence.

Even if it's possible examine the errors sequence, it's recommended quit with appropriate error code. The library **help subsystem** will print out usage and error descriptions automatically. The parser default instance is configured to output this text to ``Console.Error``.

This small hierarchy is modeled like an **F#** discriminated union. You don't need a type cast to discover which derived you got, but you can simply examine the `Tag` property.

Two convenience extension methods will help you access values:
```csharp
var result = Parser.Default.ParseArguments<Options>(args)
  .WithParsed(options => ...) // options is an instance of Options type
  .WithNotParsed(errors => ...) // errors is an sequence of type IEnumerable<Error>
```

These methods accept a `System.Action` lambda, but if you prefer a more correct functional approach, you can transform the parser result into any other value using `Return(...)`:
```csharp
// you can directly turn the result into an exit code for example
int Main(string[] args) {
  return Parser.Default.ParseArguments<Options>(args)
    .Return(
      options => RunAndReturnExitCode(options),
      _ => 1);
}
```

## Verbs

To take advantage of verb commands simply an option class for each verb decorated with `[Verb]` attribute:
```csharp
[Verb("add", HelpText = "Add file contents to the index.")]
class AddOptions { //normal options here
}
[Verb("commit", HelpText = "Record changes to the repository.")]
class CommitOptions { //normal options here
}
[Verb("clone", HelpText = "Clone a repository into a new directory.")]
class CloneOptions { //normal options here
}
```

A this point you have to use a proper `ParserArguments<T1, T2...>` overload that accepts more than one type (without using the overload with variadic arguments, the library define versions with up to 16 type parameters):
```csharp
var result = Parser.Default.ParseArguments<AddOptions, CommitOptions, CloneOptions>(args);
```

In this case the `T Value` property of `ParserResult<T>` will be `object` but will contain the proper instance if parsing succeeds or `NullInstance` if fails.

The only change with normal parsing is the requirement to query the `Parsed<object>.Value` property and invoke the application logic written to handle a specific verb.

An helper extension method is provided to simplify this task:
```csharp
Parser.Default.ParseArguments<AddOptions, CommitOptions, CloneOptions>(args)
  .WithParsed<AddOptions>(opts => ...)
  .WithParsed<CommitOptions>(opts => ...)
  .WithParsed<CloneOptions>(opts => ...)
  .WithNotParsed(errs => ...)
```

Coherently with `ParseArguments<T1, T2, ...>()` overloads used for verbs, you can take advantage also of `Return<T1, T2, ...>()`. Like in the sample with a single target instance, here we turn the parsed verb into an exit code:
```csharp
int Main(string[] args) {
  return Parser.Default.ParseArguments<AddOptions, CommitOptions, CloneOptions>(args)
    .Return(
      (AddOptions opts) => RunAddAndReturnExitCode(opts),
      (CommitOptions opts) => RunCommitAndReturnExitCode(opts),
      (CloneOptions opts) => RunCloneAndReturnExitCode(opts),
      errs => 1);
}
```

In this scenario the parser supplies you an additional `help` verb that allows:
```bash
$ app help clone
```
In this way application users can display specific verb command help screen.
```bash
$ app help
```
Or will display an help screen for available verbs.

## Immutable Target

If you develop according to functional programming, you probably won't define a mutable type like the ones presented in samples.

You're free to define an immutable type:
```csharp
class Options {
  private readonly IEnumerable<string> files;
  private readonly bool verbose;
  private readonly long offset;

  public Options(IEnumerable<string> files, bool verbose, long offset) {
    this.files = files;
    this.verbose = verbose;
    this.offset = offset;
  }

  [Option]
  public IEnumerable<string> Files { get { return files; } }

  [Option]
  public bool Verbose { get { return verbose; } }

  [Option]
  public long Offset { get { return offset; } ]
}
```

The parser will rank this class as immutable by the absence of public property setters and fields.

This is the same feature that allow you to parse against an **F#** record:
```fsharp
type options = {
  [<Option>] files : seq<string>;
  [<Option>] verbose : bool;
  [<Option>] offset : option int64;
}
```

As you can see the `options.offset` record member was defined as `option<int64>` since the library has full support for `option<'a>` (full CLR name type name `Microsoft.FSharp.Core.FSharpOption<T>`).

## Need help?

This section is the a reduced version of full wiki, still dedicated to latest stable. Sometimes old informations can be adapted to **2.0.x**, but if not feel free to ask opening an issue. 