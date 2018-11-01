**Note: Self-bots are against Discord's TOS and you may be banned. If you want to use one, you might want to avoid using your main account.**

# How do I get my token?

1. Log in to the account you would like to use with the Discord desktop app.
2. Press `Ctrl + Shift + I` or `Cmd + Shift + I` on Mac.
3. At the top of the debug window, click `Network`.
4. Start typing in a random channel.
5. Click on the `typing` XHR request.
6. Click `Headers`.
7. Scroll down to request headers and find where it says `authorization:`.
8. Copy the text after that, it should look something like `R6GCGOhZAHYczpkWZNw0`. Make sure not to copy the `content-length`. This is your token.

# How do I get my client id?

Get the user id of your account. See [getting a Discord id](https://github.com/OrangutanGaming/Discord-bots/wiki/Getting-a-Discord-ID)
