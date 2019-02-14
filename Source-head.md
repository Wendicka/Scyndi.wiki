Except for source files called with the "#include" directive all files must begin with either a "MODULE", "PROGRAM" or "SCRIPT".

"PROGRAM" is meant for full 'stand-alone' programs. I chose this getup to make Scyndi aware if you are going for a full program or just a script. When translating to JavaScript pages the heading "SCRIPT" may be more suitable. The big difference is that "PROGRAM" requires a "main" function, where a "SCRIPT" does not. 

"MODULE" is strictly used for modules which can be imported in a "USE" clause. 