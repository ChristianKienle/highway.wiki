1. [Install highway](#) in 60 seconds or less.
2. Open Terminal, `cd` to your Xcode or Swift Package Manager project.
3. Create your first highway build tool: `highway init`
4. Run it: `highway` (simply prints `hello world`)
5. Want to do more than `hello world`?
    * Either: `vim _highway/main.swift`
    * or: `highway generate` (generates an Xcode project)

By using the generated Xcode project you get code completion, debugging, live issues, ability to refactor etc.

## Installing highway
Simply paste the following command into a terminal of your choice.

```
pushd $(mktemp -d -t highway) && \
git clone -b master https://github.com/ChristianKienle/highway.git highway && \
./highway/scripts/bootstrap.sh --interactive && popd
```

This will checkout highway and run the bootstrap script. The bootstrap script is building highway using Swift Package Manager. The built highway command line tool will be placed (alongside other stuff) in `~/.highway`. Make sure to add `~/.highway/bin` to your `$PATH` after the bootstrap process is finished.

## Setting up highway
After installing highway make sure to add `~/.highway/bin` to your `$PATH`. Here is one way to do it:

```
$ echo "PATH=$PATH:${HOME}/.highway/bin" >> ${HOME}/.profile
```

Then open a new terminal window, so that the new `PATH` takes effect. Check your installation:

```
$ highway --version
$ highway help
```

## Hello World (the fun part)
With highway you can do just about anything. Highway is not specifically made for a specific task. You can think of it as a command line tool (+ support frameworks) that make is easy to manage, build and execute Swift code from the command line. One use case that comes immediately to mind is to use highway to build, test, deploy and release iOS/macOS apps.

Open Terminal and create an empty directory:

```
$ mkdir my_new_project
$ cd my_new_project
```

Now you can create the simplest thing highway can think of: A *_highway directory*:

```
$ highway init
```

This creates a directory directory named `_highway`. You can have a look at the contents of the directory if you want. It is just a Swift Package Manager compatible project with a single Swift file, `main.swift`. In the directory containing the `_highway` directory execute:

```
$ highway
```

Yes: Without any arguments. This builds and runs your `_highway`. By default, this displays a list of available commands. The cool thing is that you can add new commands by simply editing the `_highway/main.swift` file.
