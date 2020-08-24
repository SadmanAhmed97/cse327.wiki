### 1.	Use Pascal casing for Class names 

public class HelloWorld
  >        {
  >             ...
  >        }

### 2.	Use Pascal casing for Method names 

void SayHello (string name)
>         {
>	        ...
>         }

### 3.	Use Camel casing for variables and method parameters 

> <br/>   int totalCount = 0;
> <br/>          void SayHello (string name)
> <br/>            {
> <br/>	            string fullMessage = "Hello " + name;
> <br/>	            ...
> <br/>            }

### 4.	Use Meaningful, descriptive words to name variables. Do not use abbreviations. 

<br/>string address
<br/>int salary 

### 5.	Use TAB for indentation. Do not use SPACES.  Define the Tab size as 4.

### 6.	Comments should be in the same level as the code (use the same level of indentation). 

### 7.	Avoid long methods

### 8.	Use easy-to-understand and specific method names.

### 9.	Numbers should not be hardcoded, use constants.

### 10.	Strings should not be hardcoded, use resource files.

### 11.	Write comments only where it’s necessary and write readable and understandable comments.

### 12.	Use proper punctuation and grammar for comments.

### 13.	Always catch only the specific exception, not generic exception. 

	void ReadFromFile (string fileName)
	{
		try
		{
			// read from file.
		}
		catch (FileIOException ex)
		{
			// log error.
			// re-throw exception depending on your case.
			throw;
		}
	}

### 14.	 When you re throw an exception, use the throw statement without specifying the original exception. This way, the original call stack is preserved.

catch
{
	// do whatever you want to handle the exception 

	throw;	
}
### 15.	 Do not write very large try-catch blocks.

### 16.	 Write your own custom exception classes if required in your application. Do not derive your custom exceptions from the base class SystemException. Instead, inherit from ApplicationException.
