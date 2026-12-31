space macro
      mov dl,13
      mov ah,2
      int 21h
    
      mov dl,10
      mov ah,2
      int 21h
endm

.model small
.stack 100h
.data
head0 db 13,10,'******************************************$'
head01 db 13,10,'*   Welcome to Karachi Airline Service   *$'
head02 db 13,10,'******************************************$'
head1 db 13,10,'* * * * * * * * * * MENU * * * * * * * * *$'
menu1 db 13,10,'*     Press 1 for Flight Booking         *$'
menu2 db 13,10,'*     Press 2 for Ticket Prices          *$'
menu3 db 13,10,'*     Press 3 for Promo Code             *$'
menu4 db 13,10,'*     Press 4 for Passengers Record      *$'
menu5 db 13,10,'*     Press 5 for Available Flights      *$'
menu6 db 13,10,'*     Press 6 for Flight Status          *$'
menu7 db 13,10,'*     Press 7 for About                  *$'
menu8 db 13,10,'*     Press 8 for Exit                   *$'
head2 db 13,10,'* * * * * * * * * * ** * * * * * * * * * *$'

menu9 db 13,10,'*     Press 1 for Arrival                *$'
menu10 db 13,10,'*     Press 2 for Departure              *$'


menu11 db 13,10,'* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *$'
menu12 db 13,10,'* SNo.   TIME        FLIGHT     TO            GATE NO:   REMARKS  *$'
menu13 db 13,10,'* 1.     12:00 pm    PK-259     Islamabad     12         On Time  *$'
menu14 db 13,10,'* 2.     12:15 pm    FA-697     Peshawar      09         Delayed  *$'
menu15 db 13,10,'* 3.     12:30 pm    IT-290     Dubai         10         On Time  *$'
menu16 db 13,10,'* 4.     12:45 pm    IN-723     Riyadh        07         On Time  *$'
menu17 db 13,10,'* 5.     12:50 pm    AU-237     Turkey        03         Canceled *$'
menu18 db 13,10,'* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *$'


menu19 db 13,10,'* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *$'
menu20 db 13,10,'* SNo.   TIME        FLIGHT     FROM        TO       GATE NO:   REMARKS  *$'
menu21 db 13,10,'* 1.     13:05 pm    IN-456     Islamabad   Karachi  05         On Time  *$'
menu22 db 13,10,'* 2.     13:20 pm    BD-698     Peshawar    Karachi  11         Canceled *$'
menu23 db 13,10,'* 3.     13:25 pm    IT-854     Dubai       Karachi  08         On Time  *$'
menu24 db 13,10,'* 4.     13:35 pm    PK-453     Riyadh      Karachi  15         Delayed  *$'
menu25 db 13,10,'* 5.     13:40 pm    US-235     Turkey      Karachi  01         Canceled *$'
menu26 db 13,10,'* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *$'

menu27 db 13,10,'* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *$'
menu28 db 13,10,'* SNo.   FLIGHT      FROM         TO          ECONOMIC FARE  EXECUTIVE FARE *$'
menu29 db 13,10,'* 1.     PK-247      Karachi      Islamabad   50000           60000         *$'
menu30 db 13,10,'* 2.     IT-686      Karachi      Peshawar    60000           70000         *$'
menu31 db 13,10,'* 3.     IN-253      Karachi      Dubai       30000           40000         *$'
menu32 db 13,10,'* 4.     US-357      Karachi      Riyadh      80000           90000         *$'
menu33 db 13,10,'* 5.     AU-582      Karachi      Turkey      40000           50000         *$'
menu34 db 13,10,'* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *$'

menu35 db 13,10,'* * * * * * * * * * * * * * * * * * * * * * *$'
menu36 db 13,10,'* SNO:    COUNTRY    CAPITAL         TICKET PRICE   *$'
menu37 db 13,10,'* 1.      USA        Washington DC   50000          *$'
menu38 db 13,10,'* 2.      India      New Delhi       30000          *$'
menu39 db 13,10,'* 3.      France     Paris           80000          *$'
menu40 db 13,10,'* 4.      UAE        Dubai           20000          *$'
menu41 db 13,10,'* 5.      Italy      Rome            60000          *$'
menu42 db 13,10,'* * * * * * * * * * * * * * * * * * * * * * *$'

choice db 13,10, 'Enter your choice: $'
retry  db 13,10, 'Want to check something else? [y/n]: $'
msg db 13,10,'This Program is created by Muhammad Maaz Baloch$'

booked db 0                       ; 0 = no passenger saved yet, 1 = saved
norec db 13,10,'No passenger record found. Book a flight first!$'
bookmsg db 13,10,'Your flight is booked successfully!$'

arr1 db 20 dup ('$')
msg1 db 13,10,'Name: $'
nam db 13,10,'Name = $'

arr2 db 20 dup ('$')
msg2 db 13,10,'Surname: $'
surnam db 13,10,'Surname = $'

arr3 db 20 dup ('$')
msg3 db 13,10,'Gender: $'
gender db 13,10,'Gender = $'

arr4 db 20 dup ('$')
msg4 db 13,10,'Date of Birth: $'
dob db 13,10,'Date of Birth = $'

arr5 db 20 dup ('$')
msg5 db 13,10,'From: $'
from db 13,10,'From = $'

arr6 db 20 dup ('$')
msg6 db 13,10,'To: $'
to db 13,10,'To = $'

arr7 db 20 dup ('$')
msg7 db 13,10,'Passport No#: $'
pasp db 13,10,'Passport No# = $'

arr8 db 20 dup ('$')
msg8 db 13,10,'Nationality: $'
national db 13,10,'Nationality = $'

msg9 db 13,10,'Enter promo: $'
valid db 13,10,'Valid Promo!$'
invalid db 13,10,'Invalid Promo!$'
promo1 db 'maaz321'

input db 13,10,'Press 1 for First Class',13,10,'Press 2 for Business Class',13,10,'Press 3 for Premium',13,10,'Press 4 for Economy Class',13,10,'Choose Class for ticket :', '$'
first db 13,10,'First Class price = Rs 5000$'
business db 13,10,'Business Class price = Rs 4000$'
premium db 13,10,'Premium Class price = Rs 3000$'
economy db 13,10,'Economy Class price = Rs 2000$'

msgp db 13,10,'The new Discounted prices are $'
first1 db 13,10,'First Class price = Rs 3000$'
business1 db 13,10,'Business Class price = Rs 2000$'
premium1 db 13,10,'Premium Class price = Rs 1500$'
economy1 db 13,10,'Economy Class price = Rs 1000$'
new1 db 13,10,'Would you like to book the flight now $'
new2 db 13,10,'press n for new upgraded flight or e to exit  $'
booknew db 13,10,'Which class would you like to book $'
total db 13,10,'Your new total is $'


.code
main proc
      mov ax,@data
      mov ds,ax
  menu:
      mov ax,0003h            ; clear the screen before showing the menu
      int 10h

      lea dx,head0
      mov ah,9
      int 21h

      lea dx,head01
      mov ah,9
      int 21h

      lea dx,head02
      mov ah,9
      int 21h

      lea dx,head1
      mov ah,9
      int 21h

      lea dx,menu1
      mov ah,9
      int 21h

      lea dx,menu2
      mov ah,9
      int 21h

      lea dx,menu3
      mov ah,9
      int 21h

      lea dx,menu4
      mov ah,9
      int 21h

      lea dx,menu5
      mov ah,9
      int 21h

      lea dx,menu6
      mov ah,9
      int 21h

      lea dx,menu7
      mov ah,9
      int 21h

      lea dx,menu8
      mov ah,9
      int 21h

      lea dx,head2
      mov ah,9
      int 21h

  _cmp:
      space; macro is being called

      lea dx,choice
      mov ah,9
      int 21h

      call getkey

      cmp al,'1'
      je go1

      cmp al,'2'
      je go2

      cmp al,'3'
      je go3

      cmp al,'4'
      je go4

      cmp al,'5'
      je go5

      cmp al,'6'
      je go6

      cmp al,'7'
      je go7

      cmp al,'8'
      je go8

      jmp menu              

  go1: jmp _booking
  go2: jmp prices
  go3: jmp _promo
  go4: jmp passrec
  go5: jmp available_flights
  go6: jmp flight_status
  go7: jmp about
  go8: jmp _exit

  _booking:
      call booking
      jmp _retry

  prices:
      lea dx,menu35
      mov ah,9
      int 21h

      lea dx,menu36
      mov ah,9
      int 21h

      lea dx,menu37
      mov ah,9
      int 21h

      lea dx,menu38
      mov ah,9
      int 21h

      lea dx,menu39
      mov ah,9
      int 21h

      lea dx,menu40
      mov ah,9
      int 21h

      lea dx,menu41
      mov ah,9
      int 21h

      lea dx,menu42
      mov ah,9
      int 21h

      jmp _retry

  _promo:
    mov bx,offset promo1

    lea dx,msg9
    mov ah,9
    int 21h

    mov cx,7
    mov dh,0                ; dh = 1 if any letter is wrong
   Pcode:
    mov ah,1
    int 21h

    cmp al,13
    jne Pcheck
    cmp cx,7                ; Enter before any letter is a leftover, skip it
    je Pcode
    jmp _invalid            ; Enter in the middle, code is too short
   Pcheck:
    or al,20h               ; MAAZ321 works like maaz321
    cmp al,[bx]
    je Psame
    mov dh,1                ; wrong letter, but keep reading all 7
   Psame:
    inc bx
    loop Pcode

   Pflush:
    mov ah,1                ; read the rest of the line until Enter
    int 21h

    cmp al,13
    je Pdone
    mov dh,1               
    jmp Pflush
   Pdone:

    cmp dh,0
    jne _invalid

    lea dx,valid
    mov ah,9
    int 21h

    jmp validcode

  _invalid:
    lea dx,invalid
    mov ah,9
    int 21h

    jmp _retry

  validcode:
    lea dx,msgp
    mov ah,9
    int 21h

    lea dx,first1
    mov ah,9
    int 21h

    lea dx,business1
    mov ah,9
    int 21h

    lea dx,premium1
    mov ah,9
    int 21h

    lea dx,economy1
    mov ah,9
    int 21h

    lea dx,new1
    mov ah,9
    int 21h

    lea dx,new2
    mov ah,9
    int 21h

   askne:
    call getkey

    or al,20h               ; makes N and E work like n and e
    cmp al,'n'
    je newbook

    cmp al,'e'
    je goexit

    jmp askne               ; wrong key, ask again
   goexit:
    jmp _exit

  newbook:
    lea dx,booknew
    mov ah,9
    int 21h

    lea dx,input
    mov ah,9
    int 21h

    call getkey

    cmp al,'1'
    je book1

    cmp al,'2'
    je book2

    cmp al,'3'
    je book3

    cmp al,'4'
    je book4

    jmp newbook             ; wrong key, ask the class again

  book1:
    lea dx,total
    mov ah,9
    int 21h

    lea dx,first1
    mov ah,9
    int 21h
    jmp bookdone

  book2:
    lea dx,total
    mov ah,9
    int 21h

    lea dx,business1
    mov ah,9
    int 21h
    jmp bookdone

  book3:
    lea dx,total
    mov ah,9
    int 21h

    lea dx,premium1
    mov ah,9
    int 21h
    jmp bookdone

  book4:
    lea dx,total
    mov ah,9
    int 21h

    lea dx,economy1
    mov ah,9
    int 21h

  bookdone:
    call bookinfo           ; take passenger details
    jmp _retry

  available_flights:
      lea dx,menu27
      mov ah,9
      int 21h

      lea dx,menu28
      mov ah,9
      int 21h

      lea dx,menu29
      mov ah,9
      int 21h

      lea dx,menu30
      mov ah,9
      int 21h

      lea dx,menu31
      mov ah,9
      int 21h

      lea dx,menu32
      mov ah,9
      int 21h

      lea dx,menu33
      mov ah,9
      int 21h

      lea dx,menu34
      mov ah,9
      int 21h

      jmp _retry

  flight_status:
      lea dx,head1
      mov ah,9
      int 21h

      lea dx,menu9
      mov ah,9
      int 21h

      lea dx,menu10
      mov ah,9
      int 21h

      lea dx,head2
      mov ah,9
      int 21h

      space

      lea dx,choice
      mov ah,9
      int 21h

      call getkey

      cmp al,'1'
      je arrival

      cmp al,'2'
      je departure

      jmp menu

   arrival:
      lea dx,menu19
      mov ah,9
      int 21h

      lea dx,menu20
      mov ah,9
      int 21h

      lea dx,menu21
      mov ah,9
      int 21h

      lea dx,menu22
      mov ah,9
      int 21h

      lea dx,menu23
      mov ah,9
      int 21h

      lea dx,menu24
      mov ah,9
      int 21h

      lea dx,menu25
      mov ah,9
      int 21h

      lea dx,menu26
      mov ah,9
      int 21h

      jmp _retry

   departure:
      lea dx,menu11
      mov ah,9
      int 21h

      lea dx,menu12
      mov ah,9
      int 21h

      lea dx,menu13
      mov ah,9
      int 21h

      lea dx,menu14
      mov ah,9
      int 21h

      lea dx,menu15
      mov ah,9
      int 21h

      lea dx,menu16
      mov ah,9
      int 21h

      lea dx,menu17
      mov ah,9
      int 21h

      lea dx,menu18
      mov ah,9
      int 21h

      jmp _retry

  passrec:
      cmp booked,0
      jne showit

      lea dx,norec            ; nobody has booked yet
      mov ah,9
      int 21h

      jmp _retry
   showit:
      call showrec
      jmp _retry

  about:
      lea dx,msg
      mov ah,9
      int 21h

      jmp _retry

 _retry:
     lea dx,retry
     mov ah,9
     int 21h

     call getkey

     or al,20h               ; Y becomes y, N becomes n

     cmp al,'y'
     jne checkn
     jmp menu

   checkn:
     cmp al,'n'
     jne _retry              ; any other key, ask again

  _exit:
      mov ax,4c00h            ; exit with return code 0
      int 21h
    main endp


; ---------- class selection, then passenger details ----------
booking proc
   class:
    lea dx,input
    mov ah,9
    int 21h

    call getkey

    cmp al,'1'
    je _first

    cmp al,'2'
    je _business

    cmp al,'3'
    je _premium

    cmp al,'4'
    je _economy

    jmp class               ; wrong key, ask the class again

  _first:
    lea dx,first
    mov ah,9
    int 21h

    jmp book
  _business:
    lea dx,business
    mov ah,9
    int 21h

    jmp book
  _premium:
    lea dx,premium
    mov ah,9
    int 21h

    jmp book
  _economy:
    lea dx,economy
    mov ah,9
    int 21h

  book:
    call bookinfo
    ret
booking endp


; ---------- takes the 8 passenger fields and prints the record ----------
bookinfo proc
    lea dx,msg1
    mov ah,9
    int 21h
    mov di,offset arr1
    call getstr

    lea dx,msg2
    mov ah,9
    int 21h
    mov di,offset arr2
    call getstr

    lea dx,msg3
    mov ah,9
    int 21h
    mov di,offset arr3
    call getstr

    lea dx,msg4
    mov ah,9
    int 21h
    mov di,offset arr4
    call getstr

    lea dx,msg5
    mov ah,9
    int 21h
    mov di,offset arr5
    call getstr

    lea dx,msg6
    mov ah,9
    int 21h
    mov di,offset arr6
    call getstr

    lea dx,msg7
    mov ah,9
    int 21h
    mov di,offset arr7
    call getstr

    lea dx,msg8
    mov ah,9
    int 21h
    mov di,offset arr8
    call getstr

    mov booked,1            ; now a record exists

    space
    call showrec

    lea dx,bookmsg
    mov ah,9
    int 21h
    ret
bookinfo endp


; ---------- reads one key, skips Enter ----------
getkey proc
   gk:
    mov ah,1
    int 21h

    cmp al,13
    je gk
    ret
getkey endp


; ---------- DI = address of the array to fill ----------
; first it fills the array with '$' (removes old data),
; then reads keys until Enter, maximum 19 letters
getstr proc
    push ax
    push cx
    push si
    push di

    mov si,di
    mov cx,20
   clr:
    mov byte ptr [si],'$'
    inc si
    loop clr

    mov cx,19
   rd:
    mov ah,1
    int 21h

    cmp al,13
    jne notenter
    cmp cx,19               ; nothing typed yet, so this Enter is a leftover
    jne endrd
    mov dl,10               ; go to the next line and keep waiting
    mov ah,2
    int 21h
    jmp rd
   notenter:
    cmp al,8                ; Backspace
    jne notback
    cmp cx,19
    je backempty            ; nothing typed, nothing to delete
    dec di
    mov byte ptr [di],'$'
    inc cx
    mov dl,' '              ; wipe the letter on the screen
    mov ah,2
    int 21h
    mov dl,8
    mov ah,2
    int 21h
    jmp rd
   backempty:
    mov dl,' '              ; cursor moved left over the label, put it back
    mov ah,2
    int 21h
    jmp rd
   notback:
    cmp al,'$'              ; $ would end the string early, so do not store it
    je wipe
    cmp cx,0                ; array is full, ignore extra letters
    je wipe

    mov [di],al
    inc di
    dec cx
    jmp rd
   wipe:
    mov dl,8                ; remove the ignored key from the screen
    mov ah,2
    int 21h
    mov dl,' '
    mov ah,2
    int 21h
    mov dl,8
    mov ah,2
    int 21h
    jmp rd

   endrd:
    pop di
    pop si
    pop cx
    pop ax
    ret
getstr endp


; ---------- prints the saved passenger record ----------
showrec proc
    lea dx,nam
    mov ah,9
    int 21h

    lea dx,arr1
    mov ah,9
    int 21h

    lea dx,surnam
    mov ah,9
    int 21h

    lea dx,arr2
    mov ah,9
    int 21h

    lea dx,gender
    mov ah,9
    int 21h

    lea dx,arr3
    mov ah,9
    int 21h

    lea dx,dob
    mov ah,9
    int 21h

    lea dx,arr4
    mov ah,9
    int 21h

    lea dx,from
    mov ah,9
    int 21h

    lea dx,arr5
    mov ah,9
    int 21h

    lea dx,to
    mov ah,9
    int 21h

    lea dx,arr6
    mov ah,9
    int 21h

    lea dx,pasp
    mov ah,9
    int 21h

    lea dx,arr7
    mov ah,9
    int 21h

    lea dx,national
    mov ah,9
    int 21h

    lea dx,arr8
    mov ah,9
    int 21h
    ret
showrec endp

end main