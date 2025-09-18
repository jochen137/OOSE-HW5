Name the design pattern the above class implements and explain the named design pattern in a sentence.
It implements the Factory design pattern. The Factory pattern provides an interface for creating objects in a superclass but allows subclasses (or logic) to decide which implementation to make

1. Why does it make sense to make the constructor of CreateImageReader class private?
The constructor of CreateImageReader is made private to prevent direct instantiation of the class. Since all object creation is handled via the static createImageReader method, there’s no need to ever create an instance of CreateImageReader. This enforces the idea of the class being a utility/factory class only.

2. Assume fis is an instance of FileInputStream associated with a binary file that stores a GIF image. How do you make use of the above class in order to read the GIF image? Write the java statement.
ImageReader reader = CreateImageReader.createImageReader(fis);