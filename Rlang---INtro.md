	> OwnerId
	[1] "10"  "20"  "30"  "40"  "In0"
	> OwnerId=c(10,20,30, 40, 50)
	> OwnerName=c('Ravi','Suresh','Kartik', 'Omkar','Dinesh')
	> OwnerName
	[1] "Ravi"   "Suresh" "Kartik" "Omkar"  "Dinesh"
	> VehicleCountc(2,1,3,2,1)
	Error in VehicleCountc(2, 1, 3, 2, 1) : 
	  could not find function "VehicleCountc"
	> VehicleCount=c(2,1,3,2,1)
	> VehicleType=c("car","car","bike","car","bike"
	+ )
	> VehicleType
	[1] "car"  "car"  "bike" "car"  "bike"
	> ls()
	[1] "OwnerId"      "OwnerName"    "VehicleCount" "VehicleType" 
	> VehicleDetails=data.frame(OwnerId, OwnerName, VehicleType, VehicleCount)
	> VehicleDetails
	  OwnerId OwnerName VehicleType VehicleCount
	1      10      Ravi         car            2
	2      20    Suresh         car            1
	3      30    Kartik        bike            3
	4      40     Omkar         car            2
	5      50    Dinesh        bike            1
	> VehicleDetails[1,]
	  OwnerId OwnerName VehicleType VehicleCount
	1      10      Ravi         car            2
	> VehicleType=factor(VehicleType)
	> class(VehicleType)
	[1] "factor"
	> str(VehicleType)
	 Factor w/ 2 levels "bike","car": 2 2 1 2 1
	> VehicleDetails=data.frame(OwnerId, OwnerName, VehicleType, VehicleCount)
	> class(VehicleDetails)
	[1] "data.frame"
	> VehicleDetails
	  OwnerId OwnerName VehicleType VehicleCount
	1      10      Ravi         car            2
	2      20    Suresh         car            1
	3      30    Kartik        bike            3
	4      40     Omkar         car            2
	5      50    Dinesh        bike            1
	> VehicleDetails[VehicleType=="car",]
	  OwnerId OwnerName VehicleType VehicleCount
	1      10      Ravi         car            2
	2      20    Suresh         car            1
	4      40     Omkar         car            2
	> VehicleDetails[VehicleDetails$VehicleType=="car",]
	  OwnerId OwnerName VehicleType VehicleCount
	1      10      Ravi         car            2
	2      20    Suresh         car            1
	4      40     Omkar         car            2
	> VehicleDetails[max(VehicleDetails$VehicleCount),]
	  OwnerId OwnerName VehicleType VehicleCount
	3      30    Kartik        bike            3
	> VehicleDetails[VehicleDetails$VehicleCount=max(VehicleDetails$VehicleCount),]
	Error: unexpected '=' in "VehicleDetails[VehicleDetails$VehicleCount="
	> VehicleDetails[VehicleDetails$VehicleCount==max(VehicleDetails$VehicleCount),]
	  OwnerId OwnerName VehicleType VehicleCount
	3      30    Kartik        bike            3
	> 
