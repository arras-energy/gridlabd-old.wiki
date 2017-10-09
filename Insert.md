# Syntax
~~~~
#insert _name_(_var1_=_value1_, _var2_=_value2, ..., _varN_=_valueN_)
~~~~
The `#insert` macro allows a GLM file to be included with parameters set as global variables during the include.  The macro is equivalent to
~~~~
#include using(_var1_=_value1_, _var2_=_value2, ..., _varN_=_valueN_) "_name_.glm"
~~~~
