# Setup

Make an account on 9now

Make a new file called "password" in the root of this repo

Inside of it, add your email on the first line and then the password on the second line.
You can also refer to this bash script to create that file for you.
The script is located in scripts folder

TODO: Make cmd script to fix that

# Troubleshooting

### Lock is active

There's an error in the downloading process. Delete the `node.lock` file and restart the process.
If this happens consistently, do file an issue with what you were doing before.

### TargetCloseError('Frame detached.');

Still figuring out why this occurs. It seems like Puppeteer complains when you force shut it down.

### TimeoutError(`Timed out after waiting ${ms}ms`)

This is indeed a weird error. If you are able to find a bug where this consistently occurs, make a issue!

# Diagnosing Exit Codes (JavaScript file)

Use this if you are trying to figure out why the program is exiting

### Code 2

You provided an invalid option to the first question

### Code 3

Path variable was set to 0

TODO: Will need to add strong typing to all code