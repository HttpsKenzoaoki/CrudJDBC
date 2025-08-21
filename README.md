## Getting Started

Welcome to the VS Code Java world. Here is a guideline to help you get started to write Java code in Visual Studio Code.

To compile and run the project, follow these steps:

Compile the Java files, including the dependencies in the lib folder:

javac -cp "lib/*" src/*.java

Navigate to the src folder:

cd src

Run the application, ensuring the dependencies in the lib folder are loaded:

java -cp "lib/*;." Main

## Folder Structure

The workspace contains two folders by default, where:

- `src`: the folder to maintain sources
- `lib`: the folder to maintain dependencies

Meanwhile, the compiled output files will be generated in the `bin` folder by default.

> If you want to customize the folder structure, open `.vscode/settings.json` and update the related settings there.

## Dependency Management

The `JAVA PROJECTS` view allows you to manage your dependencies. More details can be found [here](https://github.com/microsoft/vscode-java-dependency#manage-dependencies).

