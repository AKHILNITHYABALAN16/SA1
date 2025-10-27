# mpmc-sa1-akhil
***MPMC_SKILL-ASSESSMENT1***
***ARRAY OF N ELEMENTS AND DISPLAY WHETHER THE NUMBER IS FOUND ARE NOT FOUND***

AIM

To write and execute an 8086 assembly language program to search for a given number in an array of N elements and display whether the number is FOUND or NOT FOUND.
______________________
APPARATUS REQUIRED

Personal Computer with DOSBOX Software.
_____________________
ALGORITHM

Start the program.

Initialize the Data Segment using MOV AX, DATA and MOV DS, AX.

Load the starting address of the array into register SI.

Load the number of elements (N) into register CL.

Load the search element into register AL.
Set a flag register (e.g., BL = 0) to indicate “not found.”

Compare the search element (AL) with each element of the array:

If a match is found, set BL = 1 and jump to step 9.

Otherwise, increment SI to point to the next element and decrement CL.

Repeat step 7 until all elements are checked (CL = 0).

If BL = 1, display “NUMBER FOUND”, else display “NUMBER NOT FOUND.”

Terminate the program using interrupt INT 21H (function 4CH).
__________________

FLOWCHART

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/b608ef2f-cf58-4b3e-b0ef-f7c00db228ef" />

PROGRAM

DATA SEGMENT
    ARR DB 10, 20, 30, 40, 50     ; Array of 5 elements
    N   DB 5                      ; Number of elements
    NUM DB 30                     ; Number to search
    MSG1 DB 'NUMBER FOUND$'
    MSG2 DB 'NUMBER NOT FOUND$'
DATA ENDS

CODE SEGMENT
ASSUME CS:CODE, DS:DATA

START:
    MOV AX, DATA
    MOV DS, AX

    MOV CL, N            ; Load number of elements
    LEA SI, ARR          ; Load address of array
    MOV AL, NUM          ; Load number to search

NEXT:
    CMP AL, [SI]         ; Compare with array element
    JE FOUND             ; If equal, jump to FOUND
    INC SI               ; Move to next element
    DEC CL               ; Decrease count
    JNZ NEXT             ; If not zero, continue loop

NOTFOUND:
    LEA DX, MSG2         ; Load "NOT FOUND" message
    MOV AH, 09H
    INT 21H
    JMP EXIT
FOUND:
    LEA DX, MSG1         ; Load "FOUND" message
    MOV AH, 09H
    INT 21H

EXIT:
    MOV AH, 4CH
    INT 21H

CODE ENDS
END START

OUTPUT
![WhatsApp Image 2025-10-27 at 22 15 16_3a13e981](https://github.com/user-attachments/assets/f6a7c8e5-7546-4a5e-becc-abadeb55fc5f)

RESULT

The program was successfully executed and verified using the 8086 simulator.

When the number is present in the array, the output displayed: “NUMBER FOUND”

When the number is not present, the output displayed: “NUMBER NOT FOUND”
