# What is the difference between token_display_name, token_literal_name, token_symbolic_name?
token_display_name, token_literal_name, token_symbolic_name are derived from displayName,getLiteralName,getSymbolicNam respectively.  
https://www.antlr.org/api/Java/org/antlr/v4/runtime/Vocabulary.html

getDisplayName(), getLiteralName(), and getSymbolicName() are methods in the ANTLR4 Vocabulary interface that provide different ways to retrieve information about a token type.  
getDisplayName(int tokenType) returns the display name of a token type. The display name is a string that represents the token type in a human-readable format. By default, it returns the first non-null result from getLiteralName(int tokenType), getSymbolicName(int tokenType), and Integer.toString(int, int). However, this behavior can be overridden by the application.  

getLiteralName(int tokenType) returns the string literal associated with a token type. If there is no string literal associated with the token type, it returns null.  

getSymbolicName(int tokenType) returns the symbolic name associated with a token type. The symbolic name is a string that represents the token type in a format that can be used unaltered in a parser grammar. If there is no symbolic name associated with the token type, it returns null.


