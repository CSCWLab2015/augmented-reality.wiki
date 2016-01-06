We would like to use the exact data structure that Nxt team uses for printing, so that we would obtain accurate visualization. A vector containing 1s and 0s represents a letter. The detailed information can be found from this [page](https://github.com/CSCWLab2015/NXT/wiki/Letter-Representation-System).

We do not want to hard code those vector into the programm, because we want the programm to be flexible to changes. If we create the corresponding Json file from the current letter representation system, it would be as follows:

Letters.json:
  ```json
{
	"A": [0, 0, 1, 0, 0, 0, 1, 0, 1, 0, 1, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 1],
	"B": [1, 1, 1, 1, 0, 1, 0, 0, 0, 1, 1, 1, 1, 1, 0, 1, 0, 0, 0, 1, 1, 1, 1, 1, 0],
	"C": [0111010001100001000101110],
	"D": [1111010001100011000111110],
	"E": [1111110000111001000011111],
	"F": [1111110000111001000010000],
	"G": [0111110000100111000101111],
	"H": [1000110001111111000110001],
	"I": [1111100100001000010011111],
	"J": [0000100001000011000101110],
	"K": [1000110010111001001010001],
	"L": [1000010000100001000011111],
	"M": [1000111011101011000110001],
	"N": [1000111001101011001110001],
	"O": [0111010001100011000101110],
	"P": [1111010001111101000010000],
	"Q": [0111010001100011001101111],
	"R": [1111010001111101000110001],
	"S": [0111110000011100000111110],
	"T": [1111100100001000010000100],
	"U": [1000110001100011000101110],
	"V": [1000110001100010101000100],
	"W": [1000110001101011010101010],
	"X": [1000101010001000101010001],
	"Y": [1000101010001000010000100],
	"Z": [1111100010001000100011111],
	"1": [],
	"2": [],
	"3": [],
	"4": [],
	"5": [],
	"6": [],
	"7": [],
	"8": [],
	"9": []
}