<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jez-lang/.github/main/profile/jez-logotype-dark.svg">
    <img src="https://raw.githubusercontent.com/jez-lang/.github/main/profile/jez-logotype-light.svg" alt="jez" width="160">
  </picture>
</h1>

Logo and logotype designed by [Gaba Ochalik](https://gabaochalik.pl) [@och.gabaochalik](https://instagram.com/och.gabaochalik)

**Where does the hedgehog patter off to at night?**

[Get started](https://jezlang.org/docs/start/first-program/) ·
[Tour](https://jezlang.org/docs/start/tour/) ·
[Documentation](https://jezlang.org/docs/) ·
[API](https://jezlang.org/docs/api/jez/) ·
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

jez runs on macOS and Linux, and on Windows as a preview. [Installers and packages](https://jezlang.org/docs/start/first-program/) bring all it needs, except `clang` in some cases, which that page explains.

```sh
jez new hello && cd hello
jez run
```

**Editors:** [VS Code](https://marketplace.visualstudio.com/items?itemName=jez-lang.jez) · [IntelliJ IDEA](https://plugins.jetbrains.com/plugin/37955) · [Zed and others](https://jezlang.org/docs/start/editors/)

## Find your way

| Repository | What is in it |
| --- | --- |
| [jez](https://github.com/jez-lang/jez) | The compiler, the library, the packages, the editor extensions and the documentation |
| [index](https://github.com/jez-lang/index) | The names of packages, for `jez add`. Add yours with a pull request. |

There are packages for [databases](https://jezlang.org/docs/library/sql/), [Kafka and Pub/Sub](https://jezlang.org/docs/packages/messages/), [Redis](https://jezlang.org/docs/packages/redis/), [gRPC](https://jezlang.org/docs/packages/grpc/), [S3](https://jezlang.org/docs/packages/s3/) and [more](https://jezlang.org/docs/packages/overview/).

> jez is young and still changes between versions. [What works today](https://jezlang.org/docs/start/status/) has the whole list. Questions, bug reports and ideas are welcome in the [issues](https://github.com/jez-lang/jez/issues), and [CONTRIBUTING.md](https://github.com/jez-lang/jez/blob/main/CONTRIBUTING.md) tells how to take part.
