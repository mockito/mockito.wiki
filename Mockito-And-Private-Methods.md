Why Mockito doesn't mock private methods?

Firstly, we are not dogmatic about mocking private methods. We just don't care about private methods because from the standpoint of testing, private methods don't exist.
Here are a couple of reasons Mockito doesn't mock private methods:

1. It requires hacking of classloaders that is never bullet proof and it changes the API (you must use custom test runner, annotate the class, etc.).
2. It is very easy to work around - just change the visibility of method from `private` to _package-protected_ (or `protected`).
3. It requires the team to spend time implementing & maintaining it. And it does not make sense given point (2) and a fact that it is already implemented in different tool ([powermock](https://github.com/jayway/powermock/)).
4. **Finally...** Mocking private methods is a hint that there is something wrong with _Object Oriented_ understanding. In OO you want objects (or roles) to collaborate, not methods. Forget about pascal & procedural code. Think in objects.