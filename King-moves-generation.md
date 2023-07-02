
This page contains descriptions of the general logic behind finding possible moves for kings.
This page will go into much less detail than the [Pawn move generation page](https://github.com/Jonas-DaiMa/chess-game/wiki/Pawn-move-generation) so it is recommended to read that first.
# Prerequisites to follow along:
* Understanding Bit-shifting - https://www.interviewcake.com/concept/java/bit-shift
* Understanding bitwise operations
* Understanding bitboards and the board representation used in this project - [See board representation wiki](https://github.com/Jonas-DaiMa/chess-game/wiki/Board-representation) 

# <i><a href="github.com">lookup-king-moves</a></i>
A king can move in 8 different directions
```
           1  2  3
           8  K  4
           7  6  5
```


A king can move in any of these directions as long as there is non of its own pieces on that square already and doing so will not result in moving to a square attacked by an opponent piece(check).

## Finding possible moves
Calculating each move is fairly simple and requires only 4 bitboards
<table style="width:100%">
<tr>
<th>White king bitboard (Current)</th>
<th>Own pieces bitboard</th>
<th>not-A-file</th>
<th>not-H-file</th>
</tr>
<tr>
<td style="text-align:center">

```
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  0  0  0  0  0  0  0
2  0  0  0  0  0  0  0  0
1  0  0  0  0  1  0  0  0
   A  B  C  D  E  D  G  H
```

</td>
<td>

```
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  0  0  1  0  0  0  0
2  0  1  0  0  1  0  1  0
1  0  0  0  0  1  0  0  0
   A  B  C  D  E  D  G  H
```

</td>
<td>

```
8  0  1  1  1  1  1  1  1
7  0  1  1  1  1  1  1  1
6  0  1  1  1  1  1  1  1
5  0  1  1  1  1  1  1  1
4  0  1  1  1  1  1  1  1
3  0  1  1  1  1  1  1  1
2  0  1  1  1  1  1  1  1
1  0  1  1  1  1  1  1  1
   A  B  C  D  E  D  G  H
```

</td>
<td>

```
8  1  1  1  1  1  1  1  0
7  1  1  1  1  1  1  1  0
6  1  1  1  1  1  1  1  0
5  1  1  1  1  1  1  1  0
4  1  1  1  1  1  1  1  0
3  1  1  1  1  1  1  1  0
2  1  1  1  1  1  1  1  0
1  1  1  1  1  1  1  1  0
   A  B  C  D  E  D  G  H
```

</td>
</tr>
</table>

To avoid moving outside of the board just like with pawns, we utilize some helper bitboards not-H-file and not-A-file. If the king is on A, we don't want to calculate positions to the left and if the king is on H we do not want to calculate positions to the right (Since they will be off the board). 

See [the directions page](https://github.com/Jonas-DaiMa/chess-game/wiki/Directions#directions-king-and-pawns) to get an overview of the number of bitshifts to calculate a move in a specific direction.

This is how each single move is calculated:
1. ((king bitboard & not-A-file) << 9)
2. (king bitboard << 8)
3. ((king bitboard & not-H-file) << 7)
4. ((king bitboard & not-H-file) >>> 1)
5. ((king bitboard & not-H-file) >>> 9) 
6. (king bitboard >>> 7)
7. ((king bitboard & not-A-file) >>> 7)
8. ((king bitboard & not-A-file) << 1)


Last but not least each we need to make sure that there is not one of our own pieces on those squares.
The way we can do that is by taking the inverse of Own pieces bitboard using the bitwise NOT operator '~' (~Own pieces bitboard)

Then we can use the bitwise and operator '&' to remove all moves where our own pieces already are located

<table style="width:100%">
<tr>
<th>King moves all possible directions</th>
<th></th>
<th>~Own pieces bitboard</th>
<th></th>
<th>King moves</th>
</tr>
<tr>
<td style="text-align:center">

```
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  0  0  0  0  0  0  0
2  0  0  0  1  1  1  0  0
1  0  0  0  1  0  1  0  0
   A  B  C  D  E  D  G  H
```

</td>
<td>&</td>
<td>

```
8  1  1  1  1  1  1  1  1
7  1  1  1  1  1  1  1  1
6  1  1  1  1  1  1  1  1
5  1  1  1  1  1  1  1  1
4  1  1  1  1  1  1  1  1
3  1  1  1  0  1  1  1  1
2  1  0  1  1  0  1  0  1
1  1  1  1  1  0  1  1  1
   A  B  C  D  E  D  G  H
```

</td>
<td>=</td>
<td>

```
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  0  0  0  0  0  0  0
2  0  0  0  1  0  1  0  0
1  0  0  0  1  0  1  0  0
   A  B  C  D  E  D  G  H
```

</td>
</tr>
</table>





