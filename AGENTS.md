# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal Java SE console application (no build tool, no framework, no dependencies).

### Technology
- **Java 18** (the VM ships with OpenJDK 21, which is forwards-compatible)
- No Maven/Gradle/Ant — compile with `javac` directly
- Uses the Java Platform Module System (`module-info.java` declares module `Example`)

### Compile & Run
```bash
# Compile (from repo root)
javac --release 18 -d bin src/module-info.java src/in/ineuron/java/Example.java

# Run
java -p bin -m Example/in.ineuron.java.Example
```

### Notes
- The `bin/` directory is gitignored and used for compiled class files.
- No automated test framework exists in this project; validation is done by running the app and checking console output.
- No lint tooling is configured; the Java compiler warnings serve as the only static check.
- No external services, databases, or Docker containers are required.
