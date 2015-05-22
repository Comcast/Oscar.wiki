# Initial Installation

		java -jar oscar.jar

# DOCSIS                                         

#### Create DOCSIS Template File

		java -jar oscar.jar -s d 3 -ftd > docsis.txt

#### Text To Binary

		java -jar oscar.jar -c -i docsis.txt -o docsis.bin

#### Binary to Text

		java -jar oscar.jar -d -s d 3 -i docsis.bin -o docsis.txt

#### Binary to Text -> Display all TLV default per specified Specification 

		java -jar oscar.jar -d verbose -s d 3 -i docsis.bin -o docsis.txt

#### Binary to Text -> Dotted OID Output

		java -jar oscar.jar -d dotted -s d 3 -i docsis.bin -o docsis.txt

#### Binary To Text -> Add OID and Display

		java -jar oscar.jar -d -s d 3 -i docsis.bin -OID [sysContact.0][1234567890][OctetString]

#### Binary To Text -> Add Downstream Frequency and Display

		java -jar oscar.jar -d -s d 3 -i docsis.bin -df 723000000

#### Binary To Text -> Add CVC Co-Sign Certificate

		java -jar oscar.jar -d -s d 3 -i docsis.bin -cvc c=COCVC.der

#### Binary To Text -> Add CVC Manufacture Certificate

		java -jar oscar.jar -s d 3 -d -i docsis.bin -cvc m=MANFUFACTURE-CVC.der

#### Binary To Text -> Add Software Download Filename

		java -jar oscar.jar -d -s d 3 -i docsis.bin -f FirmwareName.bin

#### Add TFTP Server Address IPv4

		java -jar oscar.jar -d -s d 3 -i docsis.bin -T v4=10.10.10.10

#### Binary To Text -> Add TFTP Server IPv6 Long and Short Form

		java -jar oscar.jar -s d 3 -d -i docsis.bin -T v6=2001::1

		java -jar oscar.jar -s d 3 -d -i docsis.bin -T v6=2001:558:ff2e:a92e:221:9bff:fe99:c7a0 

#### Binary To Text -> Add TLV - i.e. UpStream ChannelID

		java -jar oscar.jar -d -s d 3 -i docsis.bin -t 020101

# DPoE

#### Create DPoE Template File

		java -jar oscar.jar -s de -ftd > dpoe.txt

#### Text To Binary

		java -jar oscar.jar -c -i dpoe.txt -o dpoe.bin

#### Binary to Text

		java -jar oscar.jar -de -s d 3 -i dpoe.bin -o dpoe.txt

#### Binary To Text -> Add OID and Display

		java -jar oscar.jar -d -s de -i dpoe.bin -OID [sysContact.0][1234567890][OctetString]

#### Binary To Text -> Add CVC Co-Sign Certificate

		java -jar oscar.jar -d -s de -i dpoe.bin -cvc c=COCVC.der

#### Binary To Text -> Add CVC Manufacture Certificate

		java -jar oscar.jar -d -s de -i dpoe.bin -cvc m=MANFUFACTURE-CVC.der

#### Binary To Text -> Add Software Download Filename

		java -jar oscar.jar -d -s de -i dpoe.bin -f FirmwareName.bin

#### Binary To Text -> Add TFTP Server Address IPv4

		java -jar oscar.jar -d -s de -i dpoe.bin -T v4=10.10.10.10

#### Binary To Text -> Add TFTP Server IPv6 Long and Short Form

		java -jar oscar.jar -d -s de -i dpoe.bin -T v6=2001::1

		java -jar oscar.jar -d -s de -i dpoe.bin -T v6=2001:558:ff2e:a92e:221:9bff:fe99:c7a0 


# PacketCable 2.0

#### Create Packet Cable Template File

		java -jar oscar.jar -s p 2.0 -ftd > pktcbl-2.0.txt

#### Text To Binary

		java -jar oscar.jar -c -i pktcbl-2.0.txt -o pktcbl-2.0.bin

#### Binary To Text

		java -jar oscar.jar -d -s p 2.0 -i pktcbl-2.0.bin -o pktcbl-2.0.txt

#### Binary To Text -> Add DigitMap

		java -jar oscar.jar -s p 2.0 -dm digitMap.txt -c -i pktcbl-2.0.bin -o pktcbl-2.0-DM.bin


# UTILITIES

#### Display DigitMap

		java -jar oscar.jar -ddm -i pktcbl-2.0-DM.bin

#### Bulk Compiling

		java -jar oscar.jar -s d 3 --key key.txt --bulk txt InputDir OutputDir -df 723000000

#### Merge Building

		java -jar oscar.jar -s d 3 --key key.txt -mbb InputDir1 InputDir2 InputDir3 o=OutputDir b

#### Get TLV Definition - DestinationMACAddress	 /* TLV: [22.10.1]*/

		java -jar oscar.jar -td 22.10.1

#### HEX Dump

		java -jar oscar.jar -x -i pktcbl-2.0-DigitMap.bin

		java -jar oscar.jar -hex t -i docsis.bin