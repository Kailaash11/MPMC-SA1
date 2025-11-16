# EVEN AND ODD COUNTS IN ARRAY
# 8051 Program

## AIM
To write an assembly language program for the 8051 microcontroller that counts the number of even and odd numbers in a given array of 10 elements and stores or displays the counts.

## APPARATUS REQUIRED
- Personal computer
- Keil μVision IDE

## ALGORITHM
1. Initialize two counters, one for even numbers and one for odd numbers with zero.
2. Set the pointer to the starting address of the array in internal memory.
3. Loop through all 10 elements of the array:
     Load the current element into the accumulator.
     Check the least significant bit (LSB) of the number using bitwise AND with 01H.
     If LSB is 0, increment the even number counter.
     If LSB is 1, increment the odd number counter.
     Increment the pointer to move to the next element.
4. After processing all elements, store the even count and odd count in predefined memory locations.
5. End the program or display the counts as required.
## PROGRAM
```asm
ORG 0000H
MOV R0, #0AH       
MOV R1, #30H       
MOV A, #00H        
MOV R2, #00H       
MOV R3, #00H      
LOOP:
    MOV A, @R1     
    ANL A, #01H    
    JZ EVEN        
    INC R3         
    SJMP SKIP
EVEN:
    INC R2        
SKIP:
    INC R1         
    DJNZ R0, LOOP  
MOV 40H,R2
MOV 41H,R3

END

```

## OUTPUT
<img width="1078" height="681" alt="KAMALESH_SA1_19" src="https://github.com/user-attachments/assets/1206feb7-dde1-4bfd-b61c-8e314776e5e0" />

## RESULT
The program successfully counts the number of even and odd elements present in the 10-element array and stores the results in specific registers or memory locations which can be further used for display or processing.

