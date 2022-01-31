Perform operational mode commands, including checking system status and validating configurations.

The pan-os-python op method returns on of the following outputs:

   * An ElementTree Object
   * A String of XML 

The ElementTree object is useful if you need to parse and grab specific data but not human readable.

The string of XML is human readable and can also be converted to a string for manipulation.

### Show Clock Example

Refer to the code and output file [here](https://github.com/zackmacharia/PANOS-Automation-Tutorial/tree/main/PALO-AUTOMATION-PYTHON/Examples/OperationalCommands) on how to issue a show command using pan-os-python.