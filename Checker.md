Checker is a command line program that allows you to make sure your clist.txt has
the proper syntax so it will work correctly with Xchecklist. This is a stand alone
program so it can be run anywhere you like. It comes in three versions to match the
platform and bit size you are running.

On 64 bit Linux the syntax would be “lin_checker_64bit clist.txt 1”

The first argument is the name of the checklist you want to check.

The second argument is optional and is a number 1 – 4.

1 Will print out parser internal working (good for parser/lexer development).

2 Will evaluate expressions.

3 Will do both 1 & 2.

4 Will do regression testing. Look in regres_test1.txt for explanation and examples.