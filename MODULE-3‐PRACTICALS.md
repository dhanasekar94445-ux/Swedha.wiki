# STEGNOGRAPHY
# Practical : 1
Download the image and save it with jpg or png form 
create and give txt file
linux:
dir
cd Downloads
copy /b food.jpg + swe.txt
saving another file as : pisa.jpg
# Practical : 2
open steganpgraphy online [in chrome]
open the link 
 choose encode -> choose the image file [food.png] give a text under that
 now give encode and save the file with .txt
Go to decode-> Choose file .png give decode

NEXT:

Download open stego from chrome and install it
then download java from chrome [if there is no chrome]
download img & save it as .jpg and save a text file as H1 
 
OPEN OPENSTEGO:
...[touch - in right side] txt file
... image file
give password and hide data

 AGAIN OPEN OPENSTEGO: GIVE extract [left side]
inoru name kudutho la , andha file oda name, then yenga extract aaganumo andha edatha touch pani open panano
give password->extract data
# EXIFTOOL - Can add information for existing image
Go to firefox in linux , download and save any images with .jpeg, .png, .jpg in DOWNLOADS
Go to Linux:
cd Downloads
ls -> check whether the downloades image is there
exiftool test.jpeg [saved image name]

  **Left side=use - symbol**
  **Right side=use ""** 
exiftool -Artist="watermelon star" test.jpeg
exiftool test.jpeg
exiftool -Owner="Swe" test.jpeg
# CERTUTIL - Windows command line prompt
MAIN PURPOSE:It manages security certificates

**CREATE**
New Folder , inside Folder create a File, inside a File create a Text Document (IN DOWNLOADS)
**IN COMMAND PROMPT**
dir
cd documents
dir
cd foldername

certutil -hashfile hash.txt MD5
notepad hash.txt
certutil -hashfile hash.txt MD5
certutil -hashfile hash.txt SHA256
certutil -hashfile hash.txt SHA512

# CYBERCHEF
open cyberchef in chrome 
type something in input
UNDER FAVOURITES -> DOUBLE TAP 
To Base64 - drag to recipe box
To Hex - drag to recipe box

copy the no's from output,
delete recipe & input -> Paste the copied output in input,
Put From Base64 in recipe box

# HASHCAT
ls -lh /usr/share/wordlists  
ls -lh /usr/share/wordlist/rockyou.txt.gz  
sudo gunzip /usr/share/wordlist/rockyou.txt.gz  
ls -lh /usr/share/wordlist
wc /usr/share/wordlist/rockyou.txt  
mkdir swe
cd swe
echo -n "friends" | md5sum | cut -c1-32 > hash.txt
ls
cat hash.txt
hashcat -m o -a o hash.txt /usr/share/wordlist/rockyou.txt --force
error will come-if the error occurs put
sudo apt install pocl-opencl-icd ocl-icd-libopencl1 clinfo
hashcat -m o -a o hash.txt /usr/share/wordlist/rockyou.txt --force

# ZSTEG
It is used to identify the hidden data in the image
Command line tool-#>we can scan only the png file
IN LINUX: 
zsteg filename
convert h1.jpeg h2.png









 



