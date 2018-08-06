# sed

sed is short for **s**tream **ed**itor. 

## Syntax

```bash
sed [options] commands [streams]
```

## Basic idea

sed operates on text streams. 

Text streams consists of lines, which sed processes in a single pass. This occurs as follows:

1. Read a line into the **pattern space** buffer.
2. For each command:
   - Check for a pattern or address match against the pattern space.
   - If a command matches, apply the corresponding action/transformation. 
   - If applicable, copy data in the pattern space to the **hold space** buffer.
3. Stream the result to standard output.

There are three takeaways:

1. sed transformations are non-destructive (unless used with -i option).
2. Commands work solely off the pattern space.
3. The hold space gives the pattern space access to an earlier seen line, and can be overwritten at any time.

## Options

| Option         | Description                                      |
|----------------|--------------------------------------------------|
| -n             | Suppress automatic printing                      |
| -i[SUFFIX]     | Edit file in-place. Creates backup with [SUFFIX] |
| -f script-file | Execute commands in script-file                  |
| -e script      | Add script to commands to execute                |
| -s             | Treat files as separate, not as a stream         |

The -e flag is typically used for commands that cannot be written in a single condensed form (like \i). You can use this flag as many times as you need.

The -s flag resets the pattern space counter for each file. By default, the counter increments ignoring file boundaries (which can be a problem if, say, you want to match against file headers).

## Commands

We can separate commands with a semi-colon.

| Command | Description | Ranges | 
|---------|-------------|--------|
|    p    |             |        |
|    G    |             |        |
|    h    |             |        |

## Examples

Suppose we have the following file (called data.csv): 

> 1,"Robert Jones",34,512.48  
> 2,"Julia Smith",29,450.11  
> 5,"Jenny Oh",31,716.03  
> 8,"Thomas P. Westmore",27,1200.50  
> 11,"Leslie Wynn",28,450.87  

### 1. Print out original stream

By default, sed prints out the original stream. We can apply the empty command to see this: 

```bash 
sed ''
```
### 2. Double-spacing

By default, there is no data in the hold buffer. Hence, G applied to a stream just adds a newline
after each line.

```bash 
sed G
```
### 3. Reverse print lines

```bash
sed '1!G;h;$!d'
```

## Links
* [man page](https://linux.die.net/man/1/sed)
* [Pattern and Hold space](https://stackoverflow.com/questions/12833714/the-concept-of-hold-space-and-pattern-space-in-sed)
* [Branching](https://www.thegeekstuff.com/2009/12/unix-sed-tutorial-6-examples-for-sed-branching-operation/)
* [One-liners explained](http://www.catonmat.net/blog/sed-one-liners-explained-part-one/)
* [More examples](https://linuxconfig.org/learning-linux-commands-sed)
* [Tutorial](http://www.grymoire.com/Unix/Sed.html)