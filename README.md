# Temperature Converter in C

A beginner-friendly command-line application that converts temperatures between Celsius, Fahrenheit, and Kelvin.

## 🌡️ Features

- Convert Celsius to Fahrenheit
- Convert Celsius to Kelvin
- Convert Fahrenheit to Celsius
- Convert Fahrenheit to Kelvin
- Convert Kelvin to Celsius
- Convert Kelvin to Fahrenheit
- Clean, menu-driven interface
- Accurate temperature calculations

## 🎯 Learning Objectives

This project demonstrates fundamental C programming concepts:

- **Functions** - Modular code organization with separate conversion functions
- **Variables** - Working with `int` and `float` data types
- **User Input** - Using `scanf()` for interactive input
- **Control Structures** - `switch` statements for menu selection
- **Mathematical Operations** - Temperature conversion formulas
- **Output Formatting** - Using `printf()` with format specifiers

## 📋 Prerequisites

- GCC Compiler (MinGW for Windows, Xcode Command Line Tools for macOS, or GCC for Linux)
- Basic understanding of C syntax
- Text editor or IDE (VS Code, Code::Blocks, or any C IDE)

## 🚀 Installation & Setup

### Linux/macOS

1. **Install GCC** (if not already installed):
   ```bash
   # Ubuntu/Debian
   sudo apt-get update
   sudo apt-get install build-essential
   
   # macOS
   xcode-select --install
   ```

2. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/temperature-converter.git
   cd temperature-converter
   ```

3. **Compile the program**:
   ```bash
   gcc temp_converter.c -o temp_converter
   ```

4. **Run the program**:
   ```bash
   ./temp_converter
   ```

### Windows

1. **Install MinGW** or use an IDE like Code::Blocks

2. **Clone the repository**:
   ```cmd
   git clone https://github.com/yourusername/temperature-converter.git
   cd temperature-converter
   ```

3. **Compile the program**:
   ```cmd
   gcc temp_converter.c -o temp_converter.exe
   ```

4. **Run the program**:
   ```cmd
   temp_converter.exe
   ```

## 💻 Usage

When you run the program, you'll see a menu with 6 conversion options:

```
Temperature Converter
1. Celsius to Fahrenheit
2. Celsius to Kelvin
3. Fahrenheit to Celsius
4. Fahrenheit to Kelvin
5. Kelvin to Celsius
6. Kelvin to Fahrenheit
Enter your choice (1-6):
```

Simply enter the number corresponding to your desired conversion, then input the temperature value.

### Example Session

```
Temperature Converter
1. Celsius to Fahrenheit
2. Celsius to Kelvin
3. Fahrenheit to Celsius
4. Fahrenheit to Kelvin
5. Kelvin to Celsius
6. Kelvin to Fahrenheit
Enter your choice (1-6): 1
Enter temperature in Celsius: 100
100.00°C = 212.00°F
```

## 🧪 Test Cases

Try these to verify the program works correctly:

- **0°C** → 32°F (freezing point of water)
- **100°C** → 373.15K (boiling point of water)
- **98.6°F** → 37°C (normal body temperature)
- **273.15K** → 0°C (absolute zero reference)
- **-40°C** → -40°F (same in both scales)

## 📝 Code Structure

```c
// Main conversion functions
float celsiusToFahrenheit(float celsius)
float celsiusToKelvin(float celsius)
float fahrenheitToCelsius(float fahrenheit)
float fahrenheitToKelvin(float fahrenheit)
float kelvinToCelsius(float kelvin)
float kelvinToFahrenheit(float kelvin)

// Main function with menu system
int main()
```

## 🔧 Future Enhancements

- [ ] Add loop for multiple conversions without restarting
- [ ] Input validation (prevent temperatures below absolute zero)
- [ ] "Convert to all" option showing temperature in all three scales
- [ ] Add Rankine scale support
- [ ] Create a GUI version
- [ ] Add unit tests

## 🐛 Common Issues

**Issue**: `gcc: command not found`  
**Solution**: Install GCC compiler for your operating system

**Issue**: `error: expected ';' before '}'`  
**Solution**: Check for missing semicolons at the end of statements

**Issue**: Incorrect output values  
**Solution**: Verify you're using `float` instead of `int` for temperature variables

## 📚 Resources

- [C Programming Documentation](https://en.cppreference.com/w/c)
- [GCC Compiler Documentation](https://gcc.gnu.org/onlinedocs/)
- [Learn C Programming](https://www.learn-c.org/)

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

Your Name - David Maina



