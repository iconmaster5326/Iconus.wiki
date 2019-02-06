CCL is Iconus's input format and scripting language.

# stdlib - Standard library
## Field manipulation
* `get`
* `set`
## Variable manipulation
* `local`
## Misc. functions
* `==`
* `echo`
## &lt;nil> - Nil
## &lt;bool> - Boolean
* `bool`
## &lt;number> - Double-precision floating point number
## &lt;string> - Null-terminated string
## &lt;list> - Basic list
* `list`
## &lt;map> - Basic hash-map
* `map`
* `>map`
## &lt;function> - Functions
* `apply`
## &lt;class> - Classes
* `get-class`
* `is?`
* `to`
# filesystem - Accessing the server's filesystem
## &lt;file> - Paths and files
* `ls`: Returns a list of files.
* `cat`: Returns a str/raw by default, or something else if a correct cat handler is defined.
## &lt;str/raw> - Output of calls to `cat`
## &lt;image> - Images
# os - OS integration
## Executing commands
* `system` - calls out to an OS binary
## &lt;sys-out> - Output of system calls
