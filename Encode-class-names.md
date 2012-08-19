Since package names can be arbitrary and may begin with numberals (7zip)
or contain characters that are not great as classnames  (c++, C#),
a function is needed to remap those names to more "safe" alternatives,
in a way that maintains the following properties:

* readability; the new name should be readable, as much as possible
* reversibility & mapping: it should reflect well the original name
* standardization: it should follow established practice, if any
* extendibility: the logic should be extendable for future needs
* nameclash-free: class names are prefixed with "EB\_", by default

The function encode\_class\_name returns the encoded version of a class name
and is in turned based on an "EB\_" prefix and the encode_string function.

For the programmer, this means that if, for example, you are extending
something called C++, your class name likely is "EB\_C\_plus\_\_plus\_".

Samewise:

package name|class name
------------|----------
7zip|EB\_7zip
C#|EB\_C\_hash\_
Charm++|EB\_Charm\_plus\_\_plus\_
R|EB\_R
r|EB\_r
map\\reduce|EB\_map\_backslash\_reduce

The encoding function can handle even more complicated package names, like:
      example: '0\_foo+0x0x#-$\_\_'
      becomes: '0\_underscore\_foo\_plus\_0x0x\_hash\_\_minus\_\_dollar\_\_underscore\_\_underscore\_'
    
It has been inspired by the concepts seen at: (but in lowercase style)
* http://fossies.org/dox/netcdf-4.2.1.1/escapes_8c_source.html
* http://celldesigner.org/help/CDH_Species_01.html
* http://research.cs.berkeley.edu/project/sbp/darcsrepo-no-longer-updated/src/edu/berkeley/sbp/misc/ReflectiveWalker.java
and can be extended freely as per ISO/IEC 10646:2012 / Unicode 6.1 names:
* http://www.unicode.org/versions/Unicode6.1.0/ 
For readability of >2 words, it is suggested to use \_CamelCase\_ style.
So, yes, '\_GreekSmallLetterEtaWithPsiliAndOxia\_' *could* indeed be a fully
valid package name; package "electron" in the original spelling anyone? ;-)
