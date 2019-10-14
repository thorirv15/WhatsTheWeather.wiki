Coding style should be consistent in the implementation. So things are always done in the same way. The plan should be to write clean, understandable and efficient code above all else. Below are coding rules for this project.

* **Functions**  
  * Should be declared and set up the same way. One line functions are allowed when code is only one line (unless the line is too long).
   ```dart
   String kelvinToCelciusStr(var tempInKelvin) => 
       ((tempInKelvin - 272.15).round()).toString() + '°C';
   ```
* **Variables**
  * Should be as descriptive as possible. 
  * Member variables should start with an underscore
  * Should be written in lowerCamelCase.
  * Type of variables should be stated when possible.
* **Strings**
  * Should be concatenated in the same way, using the + operator. They should always be in single quotes.
   ```dart
   String s = 'Humidity: ' + humidity + '%';
   ```
* **If statements**  
  * Can an be in a single line if there is only one line (unless the line is too long). There should always be an else statement that follows an if statement.
* **Comments** 
   * Should be made if something is unclear or could possibly be unclear. 