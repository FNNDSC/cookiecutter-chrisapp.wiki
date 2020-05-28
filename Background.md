## Docker, Oversimplified

Docker aims to address the *"well it works on my machine"* problem, where your code might run perfectly well on your own computer but your friends can't get it up on their computers. So instead of sharing your code, what if you could straight up share a mini-computer which *contains* your code?

## Concepts

A Docker **image** is that mini-computer: it has an entire filesystem with an operating system and your code.

Images are _built_ and shared by developers like you.

Docker runs your code in a **container**. A container is an instance of an image.

Containers are sandboxed. Without your permission, containers cannot access your host files or bind to any host port.

## Resources

https://www.docker.com/101-tutorial
