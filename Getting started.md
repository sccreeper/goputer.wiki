# Getting started with goputer

Getting started with goputer.

If installing from source goto [here](#getting-started-from-source)
If you it is already installed goto [here](#getting-started-after-installation). If you want you can skip this and use goputer at [goputer.oscarcp.net](https://goputer.oscarcp.net) - which is recommended.

----

### Getting started from source

Build the source using the instructions in [README.md](https://github.com/sccreeper/goputer/blob/main/README.md).

---

### Getting started after installation

This section outlines making your first program and the basics of using goputer.

#### 1) Creating the file

- Open a text editor and create a file called `main.gpasm`, if you are using the web playground a file will be created for you.
- If you are not using the web playground - Save that file in the `build` directory where you installed goputer.

#### 2) Writing your first program

- Add a string & a colour definition to your file:

```diff
+ #def message "Hello World"
```

Definitions are goputer's way of embedding data that can be used when you run the program in the executable file. They can store numbers, bytes, and even files.

- Then add a load instruction, and the entrypoint label (`start`), this is where we start to execute code from:

```diff
#def message "Hello World"

+ #label start
+
+ lda @message

```

- Add a move instruction

```diff
#def message "Hello World"

#label start

lda @message

+ mov d0 vt
```

This moves our text which we loaded into the data (`d0`) buffer into the video text (`vt`) buffer.

- Finally add a interrupt call

```diff
#def message "Hello World"

#label start

lda @message

mov d0 vt

+ int vt
```

This calls the video text interrupt which tells goputer to render the text to the screen.

However there is one small problem with our program though: there is no colour, i.e. when we render our text we won't see anything.

But using what we have learnt so far we can fix it by:
- Adding another definition for our colour (White is `0xFFFFFFFF`)
    <details>
    <summary>Hint</summary>
    
    ```
    #def white 0xFFFFFFFF
    ```
    
    </details>
- Then loading our definition.
    <details>
    <summary>Hint</summary>
    
    ```
    lda @white
    ```
    
    </details>
- Moving the data to the video colour `vc` register.
    <details>
    <summary>Hint</summary>
    
    ```
    mov d0 vc
    ```
    
    </details>

**So then our final code should look like this:**

<details>
<summary> Show </summary>

```
#def message "Hello World"
#def white 0xFFFFFFFF

#label start

lda @message
mov d0 vt

lda @white
mov d0 vc

int vt
```
</details>

#### 3) Compiling our code

We can now compile our code by running, or if using the web playground, press the "Compile" button:

```
./goputer build hello_world.gpasm
```
This will output our bytecode file in the current working directory.

#### 4) Running our code

We can now run our code by running or if using the web playground, press the "Run" button:

```
./goputer run -f gp32 -e hello_world.gp
```
This command tells the CLI that we want to run our `hello_world.gp` program using the `gp32` frontend.

If it works you should get something like this:

![Hello world example](assets/hello_world_example.png)

#### 5) What next?

- Look at and try editing the [examples](https://github.com/sccreeper/goputer/tree/main/examples).
- Look at the rest of the [documentation](Home).
