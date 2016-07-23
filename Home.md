Welcome to the SqlPrePro wiki!

The purpose of this application is to allow for writing SQL using a simple precomiler that supports static includes of content as well as a basic macro language.

The reason I built this is to make programming in MS-SQL a lot easier for myself, with an editor to manage my project sql, and I found that a macro language allowed me to create consistency in my procs and functions with includes, and simplification of the SQL Language via macros.

as a very simple example of a macro

**select CASE WHEN name is null then 'No Name' else name end name from namestable**

using a macro defined as 
**MACRO _varNull @val, @isnull**
  **CASE WHEN @val is null then @isnull else @val end @val**
**endmacro**

can now be
**select _varNull(name, 'no name') from namestable**

**select CASE WHEN a=5 then 'A' else 'B' end myToken from namestable**
could be

**macro _IF @eval, @t, @f**
**case when @eval then @t else @f end**
**endmacro**

**select _if(a=5,'A','B') myToken from namesTable**

this allows for a large simplification opportunity.


