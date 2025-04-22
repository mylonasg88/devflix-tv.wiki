
# Installing Java for Android Development

This error indicates that Java Runtime Environment (JRE) is not installed on your system, which is required for Android development. Here's how to fix it:


## 1. Install Java Development Kit (JDK)

### macOS
```bash
# Using Homebrew
brew install openjdk@17

# After installation, link it
sudo ln -sfn /opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-17.jdk
# OR this if first try did not work
sudo ln -sfn $(brew --prefix)/opt/openjdk@17/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-17.jdk
```

### Windows

- Download and install JDK from [Oracle's website](https://www.oracle.com/java/technologies/downloads/#jdk17-windows) or

- Use [Chocolatey](https://chocolatey.org/):
```bash
choco install openjdk17
```

### Linux
```bash
sudo apt update
sudo apt install openjdk-17-jdk
```

## 2. Set JAVA_HOME Environment Variable

### macOS

Add to `~/.zshrc` or `~/.bash_profile`:

```
# Add Java to path
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
export PATH=$JAVA_HOME/bin:$PATH
```

### Windows

1. Open System Properties → Environment Variables

2. Add new System Variable:

   - Variable name: `JAVA_HOME`

   - Variable value: Path to your JDK installation (e.g., `C:\Program Files\Java\jdk-17`)


## 3. Verify Installation
`source ~/.zshrc`

```bash
java -version
javac -version
```

## 4. Rebuild Your Project
```bash
eas build -p android --profile production
```

## Best Practice Recommendations

1. Use JDK 17 LTS (Long Term Support) version for best compatibility with Android development

2. Keep your development environment up to date with the latest security patches

3. Consider using tools like SDKMAN! or Homebrew to manage Java versions

4. Document the required Java version in your project's README for other developers







