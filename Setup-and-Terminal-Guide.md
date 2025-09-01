## Installation & Setup

You can either compile Serval or use the pre-built binaries to run the application.

### Use the pre-built binaries
If pre-built binary is provided, you can use it directly without compiling the source code.
### Build from cargo
```bash
cargo install maze-serval
```

### Build from Source
```bash
# Clone the repository
git clone https://github.com/wsyxbcl/Serval.git
cd Serval

# Build the project
cargo build --release

# The binary will be available at:
./target/release/serval
```

### Environment Variables
Add the Serval binary to your system's environment variables to run it from anywhere in the terminal.  
For more detailed environment setup and installation guide, you can consult an LLM like ChatGPT or Gemini, which can provide step-by-step instructions tailored to your specific system and use case.

## Getting Help

### General Help
```bash
# Show all available commands
serval --help

# Show version information  
serval --version
```

### Command-Specific Help

```bash
# Get help for any command
serval observe --help
serval capture --help
serval extract --help
serval xmp --help

# Get help for XMP subcommands
serval xmp init --help
serval xmp update --help
serval xmp sync --help
```

## Running Serval Commands

### Basic Command Structure
```bash
serval <COMMAND> [OPTIONS] <ARGUMENTS>
```
