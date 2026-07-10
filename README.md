#include <iostream>
using namespace std;

int main() {
    // Current temperature in Brooklyn, NY
    double fahrenheit = 68.0;
    
    // Convert Fahrenheit to Celsius using the formula: C = (F - 32) / 1.8
    double celsius = (fahrenheit - 32) / 1.8;
    
    // Output the results
    cout << "Temperature Converter: Fahrenheit to Celsius 🌡️" << endl;
    cout << "================================================" << endl;
    cout << "Current temperature in Brooklyn, NY: " << fahrenheit << "°F" << endl;
    cout << "Converted to Celsius: " << celsius << "°C" << endl;
    
    return 0;
}
