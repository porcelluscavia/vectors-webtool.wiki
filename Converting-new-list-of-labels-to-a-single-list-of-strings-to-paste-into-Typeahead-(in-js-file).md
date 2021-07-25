(for Linux and OS X)
* The original list should contain ONLY the class labels, not with _PRO or any numbers after them!

These commands have to be chained, i.e. the output file of one has to be the input file of the next

awk '{ print "\""$0"\","}' input_file > output_file


sed 's/[[:space:]]//g' input_file > output_file


echo $(cat input_file) > output_file

This will produce something like ..."A", "A-LINE", "AARDVARK", "AARDWOLF", "ABACA", "ABACUS", "ABALONE", "ABAYA", "ABBE", "ABBESS", "ABBEY", "ABELE", "ABELIA", "ABM", "ABORIGINAL", "ABSINTHE", "ABUTMENT", "ABYSSINIAN", "ACACIA", "ACADEMICIAN", "ACCELERATOR", "ACCELEROMETER", "ACCENTOR", "ACCESSORY", "ACCOMMODATION", "ACCOMPANIST", "ACCOMPLICE", "ACCORDION", "ACCUMULATOR", "ACCUSED", "ACETATE", "ACHILLEA", "ACKEE", "ACONITE", "ACORN"....

Perfect to paste into the TYpeahead (predictive text) part of the javascript
