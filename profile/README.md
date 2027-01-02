<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jez-lang/.github/main/profile/jez-logotype-dark.svg">
    <img src="https://raw.githubusercontent.com/jez-lang/.github/main/profile/jez-logotype-light.svg" alt="jez" width="160">
  </picture>
</h1>

**Reads like Scala. Compiles to native code. Needs no garbage collector.**

[Get started](https://jez-lang.github.io/jez/start/first-program/) ·
[Tour](https://jez-lang.github.io/jez/start/tour/) ·
[Documentation](https://jez-lang.github.io/jez/) ·
[API](https://jez-lang.github.io/jez/api/jez/) ·
[Releases](https://github.com/jez-lang/jez/releases)

</div>

```scala
import jez.time.*
import jez.units.*

record Ride(name: String, way: Length, time: Duration) {
  fn speed: Speed = way / time
}

fn parse(line: String): Result[Ride, String] = line.split(" ") match {
  case Vector(name, km, minutes) => {
    vl way = km.toDouble.toResult("'$km' is no number")?
    vl time = minutes.toInt.toResult("'$minutes' is no number")?
    Ok(Ride(name, way * 1km, time * 1min))
  }
  case _ => Err("'$line' needs three parts")
}

fn main(): Unit =
  for (line : List("Ann 30 90", "Bo 12.5 30", "Cy far 10")) parse(line) match {
    case Ok(ride)     => print("${ride.name}: ${ride.speed.to(km/h)}")
    case Err(problem) => print("skipped: $problem")
  }
```

```text
Ann: 20.0 km/h
Bo: 25.0 km/h
skipped: 'far' is no number
```

## Why jez

- **No surprises.** There is no `null` and there are no exceptions. A value that can be missing has the type `Ride+`, and what can fail gives a `Result`.
- **No garbage collector.** Data is freed as soon as nothing uses it, and you write nothing for that.
- **No data races.** The compiler rejects programs in which two threads could change the same data.
- **Units are types.** `200m / 10s` is a `Speed`, and `200m + 10s` doesn't compile.
- **Much is included.** HTTP servers and clients, SQL, JSON, dates, tables larger than memory, tests and a formatter.

## Try it

Download the latest [release](https://github.com/jez-lang/jez/releases), unpack it, and put its folder `bin` on your `PATH`. jez runs on macOS and Linux, and needs Java 17 or newer and `clang`.

```sh
jez new hello && cd hello
jez run
```

**Editors:** [VS Code](https://marketplace.visualstudio.com/items?itemName=jez-lang.jez) · [IntelliJ IDEA](https://plugins.jetbrains.com/plugin/37955) · [Zed and others](https://jez-lang.github.io/jez/start/editors/)

## Find your way

| Repository | What is in it |
| --- | --- |
| [jez](https://github.com/jez-lang/jez) | The compiler, the library, the packages, the editor extensions and the documentation |
| [index](https://github.com/jez-lang/index) | The names of packages, for `jez add`. Add yours with a pull request. |

There are packages for [databases](https://jez-lang.github.io/jez/library/sql/), [Kafka and Pub/Sub](https://jez-lang.github.io/jez/packages/messages/), [Redis](https://jez-lang.github.io/jez/packages/redis/), [gRPC](https://jez-lang.github.io/jez/packages/grpc/), [S3](https://jez-lang.github.io/jez/packages/s3/) and [more](https://jez-lang.github.io/jez/packages/overview/).

> jez is young and still changes between versions. [What works today](https://jez-lang.github.io/jez/start/status/) has the whole list. Questions, bug reports and ideas are welcome in the [issues](https://github.com/jez-lang/jez/issues), and [CONTRIBUTING.md](https://github.com/jez-lang/jez/blob/main/CONTRIBUTING.md) tells how to take part.
