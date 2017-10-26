Welcome to the scripts wiki!
#!/bin/ksh


##################################################
##Selfheal script for WebSphere
##################################################


#
#function to check OutOfMemory exception
#

function ProcessOutOfMemory
{
	ddate=`date +%m-%d-%y" "%H:%M:%S`
	echo "$ddate" >> $LogFile
	excpOutOfMemory=`tail -500 $GCSysLogFile|grep -i "java.lang.OutOfMemoryError"|tail -1`
	
	oldRunLN=`tail -1 $LastRunOOM`
	
	if [ -z "$excpOutOfMemory" ]
    then
            excpOutOfMemory="Not found"
			OOMFound=0
    else
		
		foundLN=`cat $GCSysLogFile|grep -n "java.lang.OutOfMemoryError"|cut -d : -f 1|tail -1`
		OOMFound=1
	
	fi
	
	
	echo "===================================" >> $LogFile
    echo "======OutOfMemory Execption Check=========" >> $LogFile
    echo "===================================" >> $LogFile
    echo "OutOfMemoryError for JVM $JVMName : $excpOutOfMemory" >> $LogFile
	
	PerSign=" "
    echo "PerSign=$PerSign" >> $SendMailConfig
	Monitor="OutOfMemoryError (IBM Websphere)"
	echo "Monitor=$Monitor" >> $SendMailConfig
	
	
	if [ -z "$foundLN" ]
    then
            foundLN=0
    fi
    
	if [ $foundLN -eq $oldRunLN ] 
    then
		
		Message="$AppName - Self Heal - OutOfMemory Error Not Found - JVM $JVMName"
        Action1="Not Required"
        echo "Action1=$Action1" >> $SendMailConfig
		Threshold="Detect OutOfMemory"
		Usedpercent="Not Found"
		echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1||"
		#echo "OutOfMemoryError for JVM $JVMName : Old exception found(previous excp line no: $oldRunLN & new line no: $foundLN)" >> $LogFile
		
			
	elif [ $OOMHealFlag == "Y" ] && [ $OOMFound -eq 1 ]
	then
		
		
		
		Threshold="Detect Error"
		Usedpercent="Error Found"
		Action1="Restarting JVM"
		echo "Threshold=Detect OutOfMemory" >> $SendMailConfig
        echo "Usedpercent=Error Found" >> $SendMailConfig
		RecycleJVM "OutOfMemoryError"
		$EmailScript "Alert@gmail.com" "$HighAlertRecipients" "$Message" "$SendMailConfig"
		if [ $RestartStat -eq 1 ]
		then
			EndLoopCall continue
		fi
	
    elif [ $OOMHealFlag == "N" ] && [ $OOMFound -eq 1 ]
	then
		
		
		Message="$AppName - Self Heal - OutOfMemory Heal Flag Disabled - JVM $JVMName"
        Action1="Heal Flag Disabled"
		echo "Action1=$Action1" >> $SendMailConfig
		Threshold="Detect OutOfMemory"
		Usedpercent="Error Found"
		echo "Threshold=Detect OutOfMemory" >> $SendMailConfig
        echo "Usedpercent=Error Found" >> $SendMailConfig
        $EmailScript "mailvignesh@gmail.com" "$HighAlertRecipients" "$Message" "$SendMailConfig"
		echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
		EndLoopCall
	
	else
	
		Message="$AppName - Self Heal - OutOfMemory Error Not Found - JVM $JVMName"
        Action1="Not Required"
		Threshold="Detect OutOfMemory"
		Usedpercent="Not Found"
        echo "Action1=$Action1" >> $SendMailConfig
		echo "OutOfMemoryError for JVM $JVMName : Not Found" >> $LogFile
		echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1||"
	
	fi
	
	

}


#
#Getting Hung Threads
#

function TakeThreadDump
{
	
	processID=`$Pscommand |grep $AppName|grep -w $JVMName|grep "$JavaBin" |grep -v grep|tr -s ' '|cut -d ' ' -f2`
	kill -3 $processID
	sleep 10
	kill -3 $processID
	sleep 10
	kill -3 $processID
	sleep 10
	
    if [ $? -eq 0 ]
    then
            lastComandStat="Success"
    else
            lastComandStat="Fail"
    fi
	
	sleep 60

}



#
#Getting Hung Threads
#

function FindHungThread
{

	ddate=`date +%m-%d-%y" "%H:%M:%S`
	echo "$ddate" >> $LogFile
TotalHungThreads=`tail -500 $GCSysLogFile|grep -i "WSVR0605W:"|tail -1|awk '{for(i=1;i<=NF;i++) if ($i=="There") print $(i+2)}'`
TotalHungTime=`tail -500 $GCSysLogFile|grep -i "WSVR0605W:"|tail -1|awk '{for(i=1;i<=NF;i++) if ($i=="active") print $(i+2)}'`
echo "Threshold=$HungThreadLimit3" >> $SendMailConfig
#echo "Usedpercent=$TotalHungThreads" >> $SendMailConfig
Threshold=$HungThreadLimit3
Monitor="Hung Threads (IBM Websphere)"
echo "Monitor=$Monitor" >> $SendMailConfig

oldRunLN=`tail -1 $LastRunHungThread`


  if [ -z "$TotalHungThreads" ] || [ $TotalHungThreads -lt 1 ]
  then
       TotalHungThreads=0
  else
  
	currfoundLN=`cat $GCSysLogFile|grep -n "WSVR0605W:"|cut -d : -f 1|tail -1`
  
  fi
  
	echo "Usedpercent=$TotalHungThreads" >> $SendMailConfig
	Usedpercent=$TotalHungThreads

	if [ -z "$currfoundLN" ]
    then
            currfoundLN=0
    fi

    
	if [ $currfoundLN -eq $oldRunLN ]
    then
		
		TotalHungThreads=0
		echo "Usedpercent=$TotalHungThreads" >> $SendMailConfig
		Usedpercent=$TotalHungThreads
		
	fi

                if [ -z "$HungThreadLimit1" ] || [ $HungThreadLimit1 -lt 1 ]
                then
                                HungThreadLimit1=-10
                fi

                if [ -z "$HungThreadLimit2" ] || [ $HungThreadLimit2 -lt 1 ]
                then
                                HungThreadLimit2=-5
                                PreThreadLimit3=-1
                else
                                PreThreadLimit3=$HungThreadLimit3
                fi

              
                     echo "===================================" >> $LogFile
                     echo "======Hung Thread Check=========" >> $LogFile
                     echo "===================================" >> $LogFile
                     echo "Total number of hung threads are $TotalHungThreads and Total hung time is $TotalHungTime for JVM $JVMName" >> $LogFile


                case $((
                          (TotalHungThreads >= $HungThreadLimit1 && TotalHungThreads < $HungThreadLimit2)   * 1 +
                          (TotalHungThreads >= $HungThreadLimit2 && TotalHungThreads < $PreThreadLimit3)  * 2 +
                          (TotalHungThreads >= $HungThreadLimit3) * 3)) in
                                (1)
                                        Colour1="yellow"
                                        echo "Colour1=$Colour1" >> $SendMailConfig
                                        Action1="1st level warning"
                                        echo "Action1=$Action1" >> $SendMailConfig
                                ;;
                                (2)
                                        Colour1="orange"
                                        echo "Colour1=$Colour1" >> $SendMailConfig
                                        Action1="2nd level warning"
                                        echo "Action1=$Action1" >> $SendMailConfig
                                ;;
                                (3)
                                        Colour1="red"
                                        echo "Colour1=$Colour1" >> $SendMailConfig

                                ;;

                                (0)
                                        Colour1="green"
                                        echo "Colour1=$Colour1" >> $SendMailConfig
                                        Action1="Not Required"
                                        echo "Action1=$Action1" >> $SendMailConfig

                                ;;
                        esac



}

#
#function to check for Hung Threads
#

function ProcessHungThread
{

		ddate=`date +%m-%d-%y" "%H:%M:%S`
		echo "$ddate" >> $LogFile
        #HungThreadDumpPath=$HungThreadDumpPath"HeapThreadDump_$JVMName_"`date +%Y-%m-%d_%H.%M`".bin"

        FindHungThread
        PerSign=" "
        echo "PerSign=$PerSign" >> $SendMailConfig
		
		
        case $((
                          (TotalHungThreads >= $HungThreadLimit1 && TotalHungThreads < $HungThreadLimit2)   * 1 +
                          (TotalHungThreads >= $HungThreadLimit2 && TotalHungThreads < $PreThreadLimit3)  * 2 +
                          (TotalHungThreads >= $HungThreadLimit3) * 3)) in
                                (1)
                                        rm -f $PreTotalThreadHung
										#TakeThreadDump
                                        Message="$AppName - Self Heal - Hung Threads $TotalHungThreads and total time $TotalHungTime ms -Minor Alert JVM $JVMName"
                                        $EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
                                        echo "$Message" >> $LogFile
										echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
                                ;;
                                (2)
                                        rm -f $PreTotalThreadHung
										#TakeThreadDump
                                        Message="$AppName - Self Heal - Hung Threads $TotalHungThreads and total time $TotalHungTime ms -Medium Alert JVM $JVMName"
                                        $EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
                                        echo "$Message" >> $LogFile
										echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"

                                ;;
                                (3)
										#TakeThreadDump
                                        Message="$AppName - Self Heal - Hung Threads $TotalHungThreads and total time $TotalHungTime ms -High Alert JVM $JVMName"
                                        Action1="Monitoring"
										echo "Action1=$Action1" >> $SendMailConfig
                                        echo "$Message" >> $LogFile
                                        
                                        #echo $Message >> $LogFile
                                        FileCount=`find $(dirname $PreTotalThreadHung) -type f -name $(basename $PreTotalThreadHung) -mtime -1|wc -l`
                                        if [ -z "$AfterLimit3Checks" ] && [ $HungThreadHealFlag == "Y" ]
                                        then
											
											
                                            RecycleJVM "HungThread"
                                            $EmailScript "mailvignesh@gmail.com" "$HighAlertRecipients" "$Message" "$SendMailConfig"
											EndLoopCall continue
											
                                        elif [ $FileCount -gt 0 -a $HungThreadHealFlag == "Y" ]
                                        then

                                            LastUsedper=`cat $PreTotalThreadHung|tail -1`
                                            if [ -z "$LastUsedper" ] || [ $LastUsedper -lt 1 ]
                                            then
                                                    LastUsedper=0
                                            fi

                                            if [ `wc -l $PreTotalThreadHung| awk '{print $1}'` -ge $AfterLimit3Checks -a $TotalHungThreads -ge $LastUsedper ]
                                            then

                                                    RecycleJVM "HungThread"
                                                    $EmailScript "mailvignesh@gmail.com" "$HighAlertRecipients" "$Message" "$SendMailConfig"
                                                    EndLoopCall continue

                                            else
                                                    linecount=`wc -l $PreTotalThreadHung| awk '{print $1}'`
                                                    linecount=`expr $linecount + 1`
                                                    Action1="Hung Thread check $linecount & last Total Threads $LastUsedper"
                                                    echo "$Action1" >> $LogFile
                                                    echo "Action1=$Action1" >> $SendMailConfig
                                                    echo $TotalHungThreads >> $PreTotalThreadHung
                                                    $EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
													echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
                                            fi


                                        else

                                                if [ $HungThreadHealFlag == "N" ]
                                                then
                                                        Action1="Heal Flag Disabled"
                                                        echo "Action1=$Action1" >> $SendMailConfig
                                                        echo "$Action1" >> $LogFile
														$EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
														echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
														EndLoopCall

                                                else
                                                        Action1="Hung Thread Check 1"
                                                        echo "Action1=$Action1" >> $SendMailConfig
                                                        echo "$Action1" >> $LogFile
                                                        echo $TotalHungThreads >> $PreTotalThreadHung
														$EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
														echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
                                                fi

                                                
                                        fi

                                ;;

                                (0)
                                        rm -f $PreTotalThreadHung
                                        Message="$AppName - Self Heal - Hung Threads $TotalHungThreads and total time $TotalHungTime ms -JVM $JVMName"
                                        echo "$Message" >> $LogFile
																			
										if [ $NormalAlert == "Y" ] && [ $TotalHungThreads -gt 0 ]
                                        then
                                                $EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
                                        fi
										echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1||"
                                ;;
        esac

}


#
#function to check for Heap Memory
#

function ProcessHeapMemory
{

		ddate=`date +%m-%d-%y" "%H:%M:%S`
		echo "$ddate" >> $LogFile
        #Setting the variables

                #HeapDumpPath=$HeapDumpPath"HeapDump_$JVMName_"`date +%Y-%m-%d_%H.%M`".bin"



                GetHeapMem
                PerSign="%"
                echo "PerSign=$PerSign" >> $SendMailConfig
                        ###Action and alert based on Priority


                        case $((
                          (Usedpercent >= $UsageWarning1 && Usedpercent < $UsageWarning2)   * 1 +
                          (Usedpercent >= $UsageWarning2 && Usedpercent < $PreUsageWarning3)  * 2 +
                          (Usedpercent >= $UsageWarning3) * 3)) in
                                (1)
                                        rm -f $HighUsageStatus
                                        Message="$AppName - Self Heal - Heap space "$Usedpercent"% full -Minor Alert JVM $JVMName"
                                        $EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
										echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
                                ;;
                                (2)
                                        rm -f $HighUsageStatus
                                        Message="$AppName - Self Heal - Heap space "$Usedpercent"% full -Medium Alert JVM $JVMName"
                                        $EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
										echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
                                ;;
                                (3)
                                        Message="$AppName - Self Heal - Heap space "$Usedpercent"% full -High Alert JVM $JVMName"
                                        Action1="Monitoring"
                                        echo "Action1=$Action1" >> $SendMailConfig
                                        #echo $Message >> $LogFile
                                        FileCount=`find $(dirname $HighUsageStatus) -type f -name $(basename $HighUsageStatus) -mtime -1|wc -l`
                                        if [ -z "$AfterThresholdChecks" ] && [ $HeapHealFlag == "Y" ]
                                        then

                                                                RecycleJVM "HeapMemory"
                                                                $EmailScript "mailvignesh@gmail.com" "$HighAlertRecipients" "$Message" "$SendMailConfig"
                                                                EndLoopCall continue

                                        elif [ $FileCount -gt 0 -a $HeapHealFlag == "Y" ]
                                        then

                                                        LastUsedper=`cat $HighUsageStatus|tail -1`
                                                        if [ -z "$LastUsedper" ] || [ $LastUsedper -lt 1 ]
                                                        then
                                                                LastUsedper=0
                                                        fi
                                                        if [ `wc -l $HighUsageStatus| awk '{print $1}'` -ge $AfterThresholdChecks -a $Usedpercent -ge $LastUsedper ]
                                                        then

                                                                RecycleJVM "HeapMemory"
                                                                $EmailScript "mailvignesh@gmail.com" "$HighAlertRecipients" "$Message" "$SendMailConfig"
																EndLoopCall continue
                                                        else
                                                                linecount=`wc -l $HighUsageStatus| awk '{print $1}'`
                                                                linecount=`expr $linecount + 1`
                                                                Action1="After Threshold check $linecount & last usage $LastUsedper %"
                                                                echo "Action1=$Action1" >> $SendMailConfig
                                                                echo $Usedpercent >> $HighUsageStatus
                                                                $EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
																echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
                                                        fi


                                        else

                                                if [ $HeapHealFlag == "N" ]
                                                then
                                                        Action1="Heal Flag Disabled"
                                                        echo "Action1=$Action1" >> $SendMailConfig
														$EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
														echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
														EndLoopCall

                                                else
                                                        Action1="After Threshold Check 1"
                                                        echo "Action1=$Action1" >> $SendMailConfig
                                                        echo $Usedpercent >> $HighUsageStatus
														$EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
														echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
                                                fi

                                                
                                        fi


                                ;;

                                (0)
                                        
									rm -f $HighUsageStatus
                                    Message="$AppName - Self Heal - Heap space "$Usedpercent"% full -JVM $JVMName"

									if [ $NormalAlert == "Y" -a $Usedpercent -gt 0 ]
									then
											$EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
									fi
									echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
									
                                ;;
                        esac

                        #echo $Message >> $LogFile

}

#
#Getting Heap Memory Utiliazation
#
function GetHeapMem
{
				
                echo "===================================" >> $LogFile
                echo "======Heap Memory Check=========" >> $LogFile
                echo "===================================" >> $LogFile
				
		ddate=`date +%m-%d-%y" "%H:%M:%S`
	echo "$ddate" >> $LogFile	

#############################################################
				
		currHeapsize=`tail -1000 $GCLogFilePath|grep $GCName":"|grep -i full|tail -1`
				
				
				
	
			# # if [ `echo $currHeapsize|grep -i full|wc -l` -eq 1 ]
			# # then
				
				# # currHeapsize=`tail -500 $GCLogFilePath|grep $GCName":"|cut -d '-' -f 4|cut -d ',' -f 1|sed 's/>//g;s/K(/,/g;s/K)//g'|tail -1`
			
			# # else
			
				# # currHeapsize=""
				
			# # fi

#####################################################################
               
				if [ -z "$currHeapsize" ]
                then
                    
					echo "Heap Size: Entry not found" >> $LogFile
					totalHeapSize=0
					usedHeapSize=0
					Usedpercent=0
					
					
                else
				
					#currHeapsize=`tail -500 $GCLogFilePath|grep $GCName":"|grep -i full|cut -d '-' -f 4|sed 's/>//g;s/K(/,/g;s/K)//g'|cut -d ',' -f 1|tail -1`
					currHeapsize=`tail -1000 $GCLogFilePath|grep $GCName":"|grep -i full|cut -d '>' -f 4|cut -d ' ' -f 1|sed 's/>//g;s/K(/,/g;s/K)//g'|tail -1`
					#currHeapsize=`tail -500 $GCLogFilePath|grep $GCName":"|cut -d '-' -f 4|cut -d ',' -f 1|sed 's/>//g;s/K(/,/g;s/K)//g'|tail -1`
					echo "$currHeapsize" >> $LogFile
					totalHeapSize=`echo $currHeapsize|cut -d ',' -f 2`
					echo "Total Heap Size: $totalHeapSize""K" >> $LogFile
						
					usedHeapSize=`echo $currHeapsize|cut -d ',' -f 1`
					echo "Used Heap Size: $usedHeapSize""K" >> $LogFile
					Usedpercent=`expr 200 \* $usedHeapSize / $totalHeapSize % 2 + 100 \* $usedHeapSize / $totalHeapSize`
				
					
					#currfoundLNHeap=`cat $GCLogFilePath|awk 'c&&c--;/af type="tenured"/{print p;print $0;c=0}{p=$0}'|grep -n tenured|tail -1|cut -d : -f 1`
					currfoundLNHeap=`cat $GCLogFilePath|grep -n $GCName":"|grep -i full|tail -1|cut -d : -f 1`
						

				fi
				
				oldRunLN=`tail -1 $LastRunHeap`
				
				if [ -z "$currfoundLNHeap" ]
                then
                    currfoundLNHeap=0
                    
                fi
				
				if [ $currfoundLNHeap -eq $oldRunLN ] || [ $usedHeapSize -lt 1 ]
				then
							
					echo "Heap Usage Details Not Found" >> $LogFile
					usedHeapSize=0
					Usedpercent=0
				
				
				else
				
					echo "Heap Size: $usedHeapSize"" B $Usedpercent""% Used" >> $LogFile
				
				fi
				
				
                echo "Threshold=$UsageWarning3" >> $SendMailConfig
                echo "Usedpercent=$Usedpercent" >> $SendMailConfig
				Usedpercent=$Usedpercent
				Threshold=$UsageWarning3
                Monitor="Heap Memory (IBM Websphere)"
                echo "Monitor=$Monitor" >> $SendMailConfig

                if [ -z "$Usedpercent" ] || [ $Usedpercent -lt 1 ]
                then
				
                    Usedpercent=0
                    echo "Usedpercent=$Usedpercent" >> $SendMailConfig
                fi


                if [ -z "$UsageWarning1" ] || [ $UsageWarning1 -lt 1 ]
                then
                    UsageWarning1=-10
                fi

                if [ -z "$UsageWarning2" ] || [ $UsageWarning2 -lt 1 ]
                then
                    UsageWarning2=-5
                    PreUsageWarning3=-1
                else
                                PreUsageWarning3=$UsageWarning3
                fi

                case $((
                          (Usedpercent >= $UsageWarning1 && Usedpercent < $UsageWarning2)   * 1 +
                          (Usedpercent >= $UsageWarning2 && Usedpercent < $PreUsageWarning3)  * 2 +
                          (Usedpercent >= $UsageWarning3) * 3)) in
                                (1)
                                        Colour1="yellow"
                                        echo "Colour1=$Colour1" >> $SendMailConfig
                                        Action1="1st level warning"
                                        echo "Action1=$Action1" >> $SendMailConfig
                                ;;
                                (2)
                                        Colour1="orange"
                                        echo "Colour1=$Colour1" >> $SendMailConfig
                                        Action1="2nd level warning"
                                        echo "Action1=$Action1" >> $SendMailConfig
                                ;;
                                (3)
                                        Colour1="red"
                                        echo "Colour1=$Colour1" >> $SendMailConfig

                                ;;

                                (0)
                                        Colour1="green"
                                        echo "Colour1=$Colour1" >> $SendMailConfig
                                        Action1="Not Required"
                                        echo "Action1=$Action1" >> $SendMailConfig

                                ;;
                        esac

}

function GetHeapMemoryAIX
{

                echo "===================================" >> $LogFile
                echo "======Heap Memory Check=========" >> $LogFile
                echo "===================================" >> $LogFile
				#currHeapsize=`tail -500 $GCLogFilePath|grep "tenured freebytes"|tail -2|head -1`
                currHeapsize=`tail -500 $GCLogFilePath|awk 'c&&c--;/af type="tenured"/{print p;print $0;c=25}{p=$0}'|tail -26|awk 'c&&c--;/gc type="global"/{print p;print $0;c=12}{p=$0}'|tail -13|grep "tenured freebytes"|tail -1`
#               if [ `echo $currHeapsize|grep -i full|wc -l` -eq 1 ]
#               then
                #       currHeapsize=`tail -500 $GCLogFilePath|grep $GCName":"|cut -d '-' -f 4|cut -d ',' -f 1|sed 's/>//g;s/K(/,/g;s/K)//g'|tail -1`

                #else
                #       currHeapsize=`tail -500 $GCLogFilePath|grep $GCName":"|cut -d '-' -f 3|cut -d ',' -f 1|sed 's/>//g;s/K(/,/g;s/K)//g'|tail -1`

                #fi
                if [ -z "$currHeapsize" ]
                then

                                        echo "Heap Size: Entry not found" >> $LogFile
                                        totalHeapSize=0
                                        usedHeapSize=0
                                        Usedpercent=0


                else
				
				
				totalHeapSize=`echo $currHeapsize|cut -d '"' -f 4`
                echo "Total Heap Size: $totalHeapSize""B" >> $LogFile
                usedHeapSize=`echo $currHeapsize|cut -d '"' -f 2`
                usedHeapSize=`expr $totalHeapSize - $usedHeapSize`
                Usedpercent=`expr 200 \* $usedHeapSize / $totalHeapSize % 2 + 100 \* $usedHeapSize / $totalHeapSize`
                #Usedpercent=`echo $Usedpercent|cut -d '-' -f 2`
                #Usedpercent=`echo $currHeapsize|cut -d '"' -f 6`
				


                
				currfoundLNHeap=`cat $GCLogFilePath|awk 'c&&c--;/af type="tenured"/{print p;print $0;c=0}{p=$0}'|grep -n tenured|tail -1|cut -d : -f 1`
                

                fi
				
				oldRunLN=`tail -1 $LastRunHeap`
                
                if [ -z "$currfoundLNHeap" ]
                then
                    currfoundLNHeap=0
                    
                fi


                if [ $currfoundLNHeap -eq $oldRunLN ] || [ $usedHeapSize -lt 1 ]
                then

                        echo "Heap Usage Details Not Found" >> $LogFile
                        usedHeapSize=0
                        Usedpercent=0


                else
                     
						echo "Heap Size: $usedHeapSize""B $Usedpercent""% Used" >> $LogFile
						
				fi
				
				
                echo "Threshold=$UsageWarning3" >> $SendMailConfig
                echo "Usedpercent=$Usedpercent" >> $SendMailConfig
                Monitor="Heap Memory (IBM Websphere)"
                echo "Monitor=$Monitor" >> $SendMailConfig

                if [ -z "$Usedpercent" ] || [ $Usedpercent -lt 1 ]
                then
                                Usedpercent=0
                                echo "Usedpercent=$Usedpercent" >> $SendMailConfig
                fi


                if [ -z "$UsageWarning1" ] || [ $UsageWarning1 -lt 1 ]
                then
                                UsageWarning1=-10
                fi

                if [ -z "$UsageWarning2" ] || [ $UsageWarning2 -lt 1 ]
                then
                                UsageWarning2=-5
                                PreUsageWarning3=-1
                else
                                PreUsageWarning3=$UsageWarning3
                fi

                case $((
                          (Usedpercent >= $UsageWarning1 && Usedpercent < $UsageWarning2)   * 1 +
                          (Usedpercent >= $UsageWarning2 && Usedpercent < $PreUsageWarning3)  * 2 +
                          (Usedpercent >= $UsageWarning3) * 3)) in
                                (1)
                                        Colour1="yellow"
                                        echo "Colour1=$Colour1" >> $SendMailConfig
                                        Action1="1st level warning"
                                        echo "Action1=$Action1" >> $SendMailConfig
                                ;;
                                (2)
                                        Colour1="orange"
                                        echo "Colour1=$Colour1" >> $SendMailConfig
                                        Action1="2nd level warning"
                                        echo "Action1=$Action1" >> $SendMailConfig
                                ;;
                                (3)
                                        Colour1="red"
                                        echo "Colour1=$Colour1" >> $SendMailConfig

                                ;;

                                (0)
                                        Colour1="green"
                                        echo "Colour1=$Colour1" >> $SendMailConfig
                                        Action1="Not Required"
                                        echo "Action1=$Action1" >> $SendMailConfig

                                ;;
                        esac

}

#
#Releasing Heap Memory and hung threads
#
function RecycleJVM
{


Action1="Restarting JVM"
RecycleJVMCnt=0
if [ -f "$HourlyMaxJVMRecycle" ]
then
		CheckJVMRestartCnt=0				
		CheckJVMRestartCnt=`wc -l $HourlyMaxJVMRecycle|awk '{print $1}'`
		if [ -z "$CheckJVMRestartCnt" ]
		then
			CheckJVMRestartCnt=$(( $JVMRecycleHourlyMaxCount + 1 ))
		
		fi
		
		if [ $CheckJVMRestartCnt -lt $JVMRecycleHourlyMaxCount ]
		then
									
		
			
			echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|Restarting|"
			
			if [ -z "$ClusterName" ]
			then
				
				RestartJVM $1
				
			else
			
				#fileCnt=`ls -ltr $ClusterSharedPath|wc -l`
				fileCnt=`find $ClusterSharedPath -type f -name "Selfheal_$ClusterName*"|wc -l`
				JVMStopCnt=`find $ClusterSharedPath -type f -name "Selfheal_$ClusterName*.NotRunning"|wc -l`
				#echo "file cnt is $fileCnt and stp cnt is $JVMStopCnt"
				
				if [ -z "$fileCnt" ]
				then
		
					fileCnt=0
			
				fi
				j=1
				while [ $fileCnt -gt 0 ] && [ $j -lt 20 ]
				do
					#echo "file cnt is $fileCnt "
					if [ $fileCnt -eq 1 -a $JVMStopCnt -eq 1 ]
					then
					
						j=20
					
					else
					
						sleep $RestartWaitTime
						
					fi
								
					fileCnt=`find $ClusterSharedPath -type f -name "Selfheal_$ClusterName*"|wc -l`
				
					if [ -z "$fileCnt" ]
					then
			
						fileCnt=0
				
					fi
					#echo "j value is $j"
					j=$(( $j + 1 ))
				done
				#echo "file cnt is $fileCnt "
				if [ $fileCnt -gt 0 -a $j -ge 20 ]
				then
					
						echo "Could not restart another JVM getting restarted/Not Running within same Cluster" >> $LogFile
						Message="$AppName - Self Heal - $1 $Usedpercent $PerSign - Cannot Re-Start JVM $JVMName"
						Action1="Another JVM getting restarted/Not Running"
						echo "Action1=$Action1" >> $SendMailConfig
						#$EmailScript "mailvignesh@gmail.com" "$HighAlertRecipients" "$Message" "$SendMailConfig"
						echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|No Action Taken|$Action1|"
					
				else
				
					echo "Re-Starting JVM $JVMName in Cluster $ClusterName" >> $ClusterSharedPath1
					RestartJVM $1
					rm -f $ClusterSharedPath1
				fi
				
				
				
			fi
			
		
		else
				
				#Threshold=$JVMRecycleHourlyMaxCount
				echo "JVM restart Hourly Max count Reached" >> $LogFile
				Message="$AppName - Self Heal - $1 $Usedpercent $PerSign - Cannot Re-Start JVM $JVMName"
				Action1="JVM restart Hourly Max count Reached"
				echo "Action1=$Action1" >> $SendMailConfig
				#$EmailScript "mailvignesh@gmail.com" "$HighAlertRecipients" "$Message" "$SendMailConfig"
				echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action Taken|"
		
			
			
		fi

else

		echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|Restarting|"
			
			if [ -z "$ClusterName" ]
			then
				
				RestartJVM $1
				
			else
			
				#fileCnt=`ls -ltr $ClusterSharedPath|wc -l`
				fileCnt=`find $ClusterSharedPath -type f -name "Selfheal_$ClusterName*"|wc -l`
				JVMStopCnt=`find $ClusterSharedPath -type f -name "Selfheal_$ClusterName*.NotRunning"|wc -l`
				#echo "file cnt is $fileCnt and stp cnt is $JVMStopCnt"
				
				if [ -z "$fileCnt" ]
				then
		
					fileCnt=0
			
				fi
				j=1
				while [ $fileCnt -gt 0 ] && [ $j -lt 20 ]
				do
					#echo "file cnt is $fileCnt "
					if [ $fileCnt -eq 1 -a $JVMStopCnt -eq 1 ]
					then
					
						j=20
					
					else
					
						sleep $RestartWaitTime
						
					fi
								
					fileCnt=`find $ClusterSharedPath -type f -name "Selfheal_$ClusterName*"|wc -l`
				
					if [ -z "$fileCnt" ]
					then
			
						fileCnt=0
				
					fi
					#echo "j value is $j"
					j=$(( $j + 1 ))
				done
				#echo "file cnt is $fileCnt "
				if [ $fileCnt -gt 0 -a $j -ge 20 ]
				then
					
						echo "Could not restart another JVM getting restarted/Not Running within same Cluster" >> $LogFile
						Message="$AppName - Self Heal - $1 $Usedpercent $PerSign - Cannot Re-Start JVM $JVMName"
						Action1="Another JVM getting restarted/Not Running"
						echo "Action1=$Action1" >> $SendMailConfig
						#$EmailScript "mailvignesh@gmail.com" "$HighAlertRecipients" "$Message" "$SendMailConfig"
						echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|No Action Taken|$Action1|"
					
				else
				
					echo "Re-Starting JVM $JVMName in Cluster $ClusterName" >> $ClusterSharedPath1
					RestartJVM $1
					rm -f $ClusterSharedPath1
				fi
				
				
				
			fi
	


fi
	
}

	
function RestartJVM

{
		
        ScrtToRun=$1
        ddate=`date +%m-%d-%y" "%H:%M:%S`
		echo "$ddate" >> $LogFile
		
		processID=`$Pscommand |grep $AppName|grep -w $JVMName|grep "$JavaBin" |grep -v grep|tr -s ' '|cut -d ' ' -f2`
        echo "Running process $processID for JVM $JVMName and WebSphere_version $WASVersion" >> $LogFile
		oldPid=""
		oldPid=$processID
		

        if [ $ScrtToRun == "HeapMemory" ]
        then
                RunProcess="Heap Space"
                Message="$AppName - Self Heal - Heap space $Usedpercent % full - Re-starting JVM $JVMName"
                Action1="Restarting JVM"
                echo "Action1=$Action1" >> $SendMailConfig
                $EmailScript "mailvignesh@gmail.com" "$HighAlertRecipients" "$Message" "$SendMailConfig"
                #echo "Taking dump for running process $processID" >> $LogFile
                #$JavaBin/jmap -F -dump:format=b,file=$HeapDumpFile $processID
                #if [ $? -eq 0 ]
                #then
                        lastComandStat="Success"
                #else
                        #lastComandStat="Fail"
                #fi


        elif [ $ScrtToRun == "HungThread" ]
		then

                RunProcess="Hung Threads"
                Usedpercent=0
                Message="$AppName - Self Heal - Hung Threads $TotalHungThreads and total time $TotalHungTime ms - Re-starting JVM $JVMName"
                Action1="Restarting JVM"
                echo "Action1=$Action1" >> $SendMailConfig
                $EmailScript "mailvignesh@gmail.com" "$HighAlertRecipients" "$Message" "$SendMailConfig"
				TakeThreadDump

		elif [ $ScrtToRun == "OutOfMemoryError" ]
		then	
			RunProcess="OutOfMemory Error"
            echo "Threshold=Detect OutOfMemory Error" >> $SendMailConfig
            echo "Usedpercent=OutOfMemoryError Found" >> $SendMailConfig
			Threshold="Detect Error"
			Usedpercent="Error Found"
            Message="$AppName - Self Heal - $RunProcess Found - Re-starting JVM $JVMName"
            Action1="Restarting JVM"
            echo "Action1=$Action1" >> $SendMailConfig
            $EmailScript "mailvignesh@gmail.com" "$HighAlertRecipients" "$Message" "$SendMailConfig"
              #if [ $? -eq 0 ]
                #then
                        lastComandStat="Success"
                #else
                        #lastComandStat="Fail"
                #fi
		else
			echo "Provided input to the RecycleJVM process was incorrect please check" >> $LogFile
			echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|No Action Taken|Recycle function called with incorrect input|"
        fi

                echo "$RunProcess" >> $LogFile
                echo "$Action1" >> $LogFile

        if [ $lastComandStat == "Success" ]
        then
               echo "process id = $processID" >> $LogFile
                kill -9 $processID
				sleep 5
				kill -9 $processID
				sleep 5
				kill -9 $processID
				sleep 5
				
				OldPidChk=`$Pscommand |grep $AppName|grep -w $JVMName|grep "$JavaBin" |grep -v grep|tr -s ' '|cut -d ' ' -f2`
				
				PidChk=0
				if [ -z "$OldPidChk" ]
				then
	
					echo "Process id Killed = $processID" >> $LogFile
					PidChk=1
			
				elif [ $oldPid -eq $OldPidChk ]
				then
				
					echo "Process kill command failed" >> $LogFile
					PidChk=0
					
				else
				
						#echo " JVM Restarting by Itself as configured " >> $LogFile
						PidChk=1
				
				fi

                if [ $PidChk -eq 1 ]
                then
                        
                        rm -f $HighUsageStatus $PreTotalThreadHung
                        echo "process id $processID Killed" >> $LogFile
						sleep 60
                        VerifyJVM=`$Pscommand |grep $AppName|grep -w $JVMName|grep "$JavaBin" |grep -v grep|tr -s ' '|cut -d ' ' -f2|wc -l`
                        echo "JVM Auto start count $VerifyJVM" >> $LogFile


						if [ $VerifyJVM -lt 1 ]
                        then
						
							 echo "JVMBin and JVM NAME = $JVMBin : $JVMName" >> $LogFile
							 
							if [ -z "$JVMRestartUser" ]
							then 
									$JVMBin $JVMName
									
							else
							
								su - $JVMRestartUser -c "$JVMBin $JVMName"
								
							fi

							
							VerifyJVM=`$Pscommand |grep $AppName|grep -w $JVMName|grep "$JavaBin" |grep -v grep|tr -s ' '|cut -d ' ' -f2|wc -l`
							
                        fi


                        if [ $VerifyJVM -gt 0 ]
                        then
                                NewProcessID=`$Pscommand |grep $AppName|grep -w $JVMName|grep "$JavaBin" |grep -v grep|tr -s ' '|cut -d ' ' -f2`
                                echo "New process ID $NewProcessID for JVM $JVMName and WebSphere_version $WASVersion" >> $LogFile

                                        if [ $ScrtToRun == "HeapMemory" ]
                                        then
                                                #sleep 45
                                                #GetHeapMem
												PerSign=" "
												echo "PerSign=$PerSign" >> $SendMailConfig
												echo "Usedpercent=" >> $SendMailConfig
												Usedpercent=0
												Message="$AppName - Self Heal - $RunProcess $Usedpercent $PerSign full - Re-Started Successfully JVM $JVMName"
												
                                        elif [ $ScrtToRun == "OutOfMemoryError" ]
										then
										
											echo "Usedpercent=" >> $SendMailConfig
											Message="$AppName - Self Heal - $RunProcess - Restarted Successfully JVM $JVMName"
											Usedpercent=" "
											
										else
                                                #Usedpercent=0
												Colour1="green"
												echo "Colour1=$Colour1" >> $SendMailConfig
                                                echo "Usedpercent=$Usedpercent" >> $SendMailConfig
												Message="$AppName - Self Heal - $RunProcess - Re-Started Successfully JVM $JVMName"
                                        fi

                                        
                                        Action1="Restarted Successfully"
                                        echo "Action1=$Action1" >> $SendMailConfig
										echo "JVM $JVMName has been Restarted Successfully at $ddate" >> $HourlyMaxJVMRecycle
										RestartStat=1
										RecycleStat=1
										HeapHealFlag=N
                                        HungThreadHealFlag=N
                                        OOMHealFlag=N
										echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1||"
                        else


                                Action1="$JVMName has been killed but Restart Failed"
								ActionStatus="Restart Failed"
                                echo "Action1=$Action1" >> $SendMailConfig
                                Message="$AppName - Self Heal - $RunProcess $Usedpercent $PerSign - Restart Failed JVM $JVMName"
								mv $ClusterSharedPath1 $ClusterSharedPath2
								echo "$JVMName has been killed but Restart Failed at $ddate" >> $HourlyMaxJVMRecycle
								HeapHealFlag=N
                                HungThreadHealFlag=N
                                OOMHealFlag=N
								RecycleStat=1
								echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$ActionStatus|$Action1|"
								EndLoopCall
							
                        fi

                else

                        Action1="Restart failed(Process kill failed)"
                        echo "Action1=$Action1" >> $SendMailConfig
                        Message="$AppName - Self Heal - $RunProcess $Usedpercent $PerSign - Restart Failed JVM $JVMName"
						ActionStatus="Restart Failed"
						echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$ActionStatus|$Action1|"
                fi

        else
                echo "Dump process failed" >> $LogFile

                Action1="Restart due to dump process failed"
                echo "Action1=$Action1" >> $SendMailConfig
                Message="$AppName - Self Heal - $RunProcess $Usedpercent $PerSign - Restart Failed JVM $JVMName"
				ActionStatus="Restart Failed"
				echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$ActionStatus|$Action1|"

        fi

	rm -f $ClusterSharedPath1
}

function EndLoopCall
{
	

Parm1=$1	
if [ -z "$Parm1" ]
then
	
	echo "end loop called without param" >> $LogFile
			
else


###########################################################

	if [ $ScrtToRun == "HungThread" ]
	then
		rm -f $LastRunHungThread
		echo $currfoundLN >> $LastRunHungThread
	
	elif [ $ScrtToRun == "OutOfMemoryError" ]
	then	
		
		rm -f $LastRunOOM
		echo $foundLN >> $LastRunOOM
		
	elif [ $ScrtToRun == "HeapMemory" ]
	then
		
		rm -f $LastRunHeap
		echo $currfoundLNHeap >> $LastRunHeap
	
	else
	
		echo "end loop called with param not matching" >> $LogFile
	
	fi

##################################################################

	rm -f $SendMailConfig
	rm -f $ProcCheck
	#rm -f $ClusterSharedPath1
	
	k=$(( $k + 1 ))
	continue
fi
}

##################################################
##Start of the script 
##################################################

#
#properties call
#

file=$1

#while IFS== read -r VAR1 VAR2
#do
    #echo "VAR1=$VAR1 : VAR2=$VAR2"
 #   export "$VAR1=$VAR2"
#done < $file


######################################
#properties call
#####################################

AppNames=`cat $file|grep AppNames|cut -d '=' -f2`
AppCount=`cat $file|grep AppNames|cut -d '=' -f2|sed 's/,/ /g'|wc -w`
i=1
while [ $i -le $AppCount ]
do
	
	AppName=`echo $AppNames|cut -d ',' -f $i`
	
	JVMNames=`cat $file|grep $AppName".JVMNames"|cut -d '=' -f2`
	JVMCount=`cat $file|grep $AppName".JVMNames"|cut -d '=' -f2|sed 's/,/ /g'|wc -w`
	#echo "AppName = $AppName JVMNames= $JVMNames JVMCount= $JVMCount AppCount =$AppCount AppNames=$AppNames"
	k=1
	while [ $k -le $JVMCount ]
	do

		
		
		
		JVMName=`echo $JVMNames|cut -d ',' -f $k`
		
		
		GCName=`cat $file|grep $AppName.$JVMName".GCName"|cut -d '=' -f2`
		UsageWarning1=`cat $file|grep $AppName.$JVMName".UsageWarning1"|cut -d '=' -f2`
		UsageWarning2=`cat $file|grep $AppName.$JVMName".UsageWarning2"|cut -d '=' -f2`
		UsageWarning3=`cat $file|grep $AppName.$JVMName".UsageWarning3"|cut -d '=' -f2`
		WASVersion=`cat $file|grep $AppName.$JVMName".WASVersion"|cut -d '=' -f2`
		EmailScript=`cat $file|grep $AppName.$JVMName".EmailScript"|cut -d '=' -f2`
		ScriptLogFile=`cat $file|grep $AppName.$JVMName".ScriptLogFile"|cut -d '=' -f2`
		HeapHealFlag=`cat $file|grep $AppName.$JVMName".HeapHealFlag"|cut -d '=' -f2`
		HungThreadHealFlag=`cat $file|grep $AppName.$JVMName".HungThreadHealFlag"|cut -d '=' -f2`
		OOMHealFlag=`cat $file|grep $AppName.$JVMName".OOMHealFlag"|cut -d '=' -f2`
		AfterThresholdChecks=`cat $file|grep $AppName.$JVMName".AfterThresholdChecks"|cut -d '=' -f2`
		NormalAlert=`cat $file|grep $AppName.$JVMName".NormalAlert"|cut -d '=' -f2`
		HungThreadLimit1=`cat $file|grep $AppName.$JVMName".HungThreadLimit1"|cut -d '=' -f2`
		HungThreadLimit2=`cat $file|grep $AppName.$JVMName".HungThreadLimit2"|cut -d '=' -f2`
		HungThreadLimit3=`cat $file|grep $AppName.$JVMName".HungThreadLimit3"|cut -d '=' -f2`
		AfterLimit3Checks=`cat $file|grep $AppName.$JVMName".AfterLimit3Checks"|cut -d '=' -f2`
		ClusterName=`cat $file|grep $AppName.$JVMName".ClusterName"|cut -d '=' -f2`
		ClusterSharedPath=`cat $file|grep $AppName.$JVMName".ClusterSharedPath"|cut -d '=' -f2`
		JVMBin=`cat $file|grep $AppName.$JVMName".JVMBin"|cut -d '=' -f2`
		JavaBin=`cat $file|grep $AppName.$JVMName".JavaBin"|cut -d '=' -f2`
		GCLogFilePath=`cat $file|grep $AppName.$JVMName".GCLogFilePath"|cut -d '=' -f2`
		GCSysLogFile=`cat $file|grep $AppName.$JVMName".GCSysLogFile"|cut -d '=' -f2`
		RegularAlertRecipients=`cat $file|grep $AppName.$JVMName".RegularAlertRecipients"|cut -d '=' -f2`
		HighAlertRecipients=`cat $file|grep $AppName.$JVMName".HighAlertRecipients"|cut -d '=' -f2`
		RestartWaitTime=`cat $file|grep $AppName.$JVMName".RestartWaitTime"|cut -d '=' -f2`
		StopJVMAlertCount=`cat $file|grep $AppName.$JVMName".StopJVMAlertCount"|cut -d '=' -f2`
		JVMRestartUser=`cat $file|grep $AppName.$JVMName".JVMRestartUser"|cut -d '=' -f2`
		JVMRecycleHourlyMaxCount=`cat $file|grep $AppName.$JVMName".JVMRecycleHourlyMaxCount"|cut -d '=' -f2`
		
		
		
		if [ -z "$JVMRecycleHourlyMaxCount" ]
		then
		
			JVMRecycleHourlyMaxCount=`cat $file|grep -i "Default.JVMRecycleHourlyMaxCount"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$JVMRestartUser" ]
		then
		
			JVMRestartUser=`cat $file|grep -i "Default.JVMRestartUser"|cut -d '=' -f2`
			
		fi
		
		
		if [ -z "$RegularAlertRecipients" ]
		then
		
			RegularAlertRecipients=`cat $file|grep -i "Default.RegularAlertRecipients"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$StopJVMAlertCount" ]
		then
		
			StopJVMAlertCount=`cat $file|grep -i "Default.StopJVMAlertCount"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$HighAlertRecipients" ]
		then
		
			HighAlertRecipients=`cat $file|grep -i "Default.HighAlertRecipients"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$EmailScript" ]
		then
		
			EmailScript=`cat $file|grep -i "Default.EmailScript"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$ScriptLogFile" ]
		then
		
			ScriptLogFile=`cat $file|grep -i "Default.ScriptLogFile"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$NormalAlert" ]
		then
		
			NormalAlert=`cat $file|grep -i "Default.NormalAlert"|cut -d '=' -f2`
			
		fi
		
		
		if [ -z "$HeapHealFlag" ]
		then
		
			HeapHealFlag=`cat $file|grep -i "Default.HeapHealFlag"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$HungThreadHealFlag" ]
		then
		
			HungThreadHealFlag=`cat $file|grep -i "Default.HungThreadHealFlag"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$OOMHealFlag" ]
		then
		
			OOMHealFlag=`cat $file|grep -i "Default.OOMHealFlag"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$RestartWaitTime" ]
		then
		
			RestartWaitTime=`cat $file|grep -i "Default.RestartWaitTime"|cut -d '=' -f2`
			
		fi
		
		
		
		if [ -z "$UsageWarning1" ]
		then
		
			UsageWarning1=`cat $file|grep -i "Default.UsageWarning1"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$UsageWarning2" ]
		then
		
			UsageWarning2=`cat $file|grep -i "Default.UsageWarning2"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$UsageWarning3" ]
		then
		
			UsageWarning3=`cat $file|grep -i "Default.UsageWarning3"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$AfterThresholdChecks" ]
		then
		
			AfterThresholdChecks=`cat $file|grep -i "Default.AfterThresholdChecks"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$HungThreadLimit1" ]
		then
		
			HungThreadLimit1=`cat $file|grep -i "Default.HungThreadLimit1"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$HungThreadLimit2" ]
		then
		
			HungThreadLimit2=`cat $file|grep -i "Default.HungThreadLimit2"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$HungThreadLimit3" ]
		then
		
			HungThreadLimit3=`cat $file|grep -i "Default.HungThreadLimit3"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$AfterLimit3Checks" ]
		then
		
			AfterLimit3Checks=`cat $file|grep -i "Default.AfterLimit3Checks"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$ClusterName" ]
		then
		
			ClusterName=`cat $file|grep -i "Default.ClusterName"|cut -d '=' -f2`
			
		fi
		
		if [ -z "$ClusterSharedPath" ]
		then
		
			ClusterSharedPath=`cat $file|grep -i "Default.ClusterSharedPath"|cut -d '=' -f2`
			
		fi
		
		##################################################################################
		
		
		#
		#Command as per version
		#
		if [ `uname -a|awk '{print $1}'` == "SunOS" ]
		then
				Pscommand="/usr/ucb/ps -auwwxx"
		else
				Pscommand="ps -ef"
		fi
		
		
		#
		#Setting the variables
		#
		# RestartStat=0
		
		StatDir=$ScriptLogFile"Stat/"
		RestartStat=0
		SendMailConfig=$StatDir"Sendmail_"$AppName"_"$JVMName"_"`date +%Y-%m-%d_%H.%M`".out"
		HighUsageStatus=$StatDir"HeapUsageStatus_"$AppName"_"$JVMName".out"
		PreTotalThreadHung=$StatDir"TotalThreadHung_"$AppName"_"$JVMName".out"
		StopJVMMonitor=$StatDir"StopJVMMonitor_"$AppName"_"$JVMName".out"
		HourlyMaxJVMRecycle=$StatDir"HourlyMaxJVMRecycle_"`date +%Y-%m-%d_%H`"_"$AppName"_"$JVMName".out"
		HighUsageStatusPath=$StatDir
		#HeapDumpFile=$HeapDumpFile"HeapDump_$AppName_$JVMName_"`date +%Y-%m-%d_%H.%M`".bin"
		LastRunOOM=$StatDir"LastRunOOM_"$AppName"_"$JVMName".status"
		LastRunHungThread=$StatDir"LastRunHungThread_"$AppName"_"$JVMName".status"
		LastRunHeap=$StatDir"LastRunHeap_"$AppName"_"$JVMName".status"
		lastComandStat=" "
		currfoundLNHeap=0
		currfoundLN=0
		foundLN=0
		OOMFound=0
		
		if [ ! -d "$StatDir" ] 
		then
			mkdir $StatDir
		fi
		
		LogFile=$ScriptLogFile"SelfHeal_"$AppName"_"$JVMName"_"`date +%Y-%m-%d`".log"
		
		
		echo "AppName=$AppName" >> $SendMailConfig
		echo "JVMName=$JVMName" >> $SendMailConfig
		Serverhostname=`hostname`
		echo "Serverhostname=$Serverhostname" >> $SendMailConfig
		ScriptToRun=$2
		find $StatDir -type f -name "*.running" -mtime +2 -exec rm -f {} \;
		
		
		##########################################################################
		echo "==============START================" >> $LogFile
		ddate=`date +%m-%d-%y" "%H:%M:%S`
		echo "$ddate" >> $LogFile
		###################################################################################
		if [ -z "$GCLogFilePath" ]
		then
		
			echo "GC log file path is not mentioned property GCLogFilePath" >> $LogFile
			
		else
		
			GCLogFilePath=`ls -t $GCLogFilePath | head -n 1`
					
		fi
		
		
		#################################################################################
		echo " using GC file :  $GCLogFilePath" >> $LogFile
		GCDir=`dirname $GCLogFilePath`
		GCFile=`basename $GCLogFilePath`
		GCFileNotUpdated=`find $GCDir -type f -name "$GCFile" -mtime +2 |wc -l`
		
		#
		#Check if the process is running already
		#
		ProcCheck=$HighUsageStatusPath"Selfheal.running"
		
		
		if [ -f $ProcCheck ]
		then
				echo "===================================" >> $LogFile
				echo "Process already running" >> $LogFile
				rm -f $SendMailConfig
				exit
				exit
		
		else
			$Pscommand|grep "$0"|grep -v grep > $ProcCheck
			if [ -z "$ClusterSharedPath" ]
			then
			
				echo "ClusterSharedPath has not been set " >> $LogFile
		
			else
			
				if [ $AppName == $JVMName ]
				then
				
					ClusterSharedPath1=$ClusterSharedPath"Selfheal_"$ClusterName"_"$JVMName".Restarting"
					ClusterSharedPath2=$ClusterSharedPath"Selfheal_"$ClusterName"_"$JVMName".NotRunning"
				
				else
				
					ClusterSharedPath1=$ClusterSharedPath"Selfheal_"$ClusterName"_"$AppName"_"$JVMName".Restarting"
					ClusterSharedPath2=$ClusterSharedPath"Selfheal_"$ClusterName"_"$AppName"_"$JVMName".NotRunning"
					
				
				fi
                   #ClusterSharedPath=$ClusterSharedPath"Selfheal_$ClusterName.Restarting"
			
			fi
			
			echo "Process Running For App $AppName and JVM $JVMName -----------------" >> $LogFile
		
		
		
				#processID=`$Pscommand |grep $JVMName|grep "/opt/WebSphere/"$WASVersion|tr -s ' '|cut -d ' ' -f2`
				processID=`$Pscommand |grep $AppName|grep -w $JVMName|grep "$JavaBin"|grep -v grep|tr -s ' '|cut -d ' ' -f2|wc -l`
				
				
				
				if [ -z "$processID" ] || [ $processID -lt 1 ]
				then
						
						rm -f $PreTotalThreadHung
						rm -f $HighUsageStatus
						rm -f $ProcCheck
						#echo $TotalHungThreads >> $StopJVMMonitor
						
						
						if [ ! -z "$ClusterSharedPath" ] && [ ! -z "$ClusterName" ]
						then
							
							echo "JVM $JVMName Not Running in Cluster $ClusterName" >> $ClusterSharedPath2
						
						fi
											
						
						#ClusterFileName=`basename $ClusterSharedPath2`
						find $ClusterSharedPath -type f -name "*.NotRunning" -mtime +1 -exec rm -f {} \;
						
						
						echo "===================================" >> $LogFile
						echo "There is no process running for JVM $JVMName and WASVersion $WASVersion" >> $LogFile
						rm -f $HighUsageStatus $PreTotalThreadHung
						
						Action1="$JVMName JVM on $(dirname $GCSysLogFile) not running"
						echo "Action1=$Action1" >> $SendMailConfig
						Monitor="IBM Websphere"
						echo "Monitor=$Monitor" >> $SendMailConfig
						echo "Threshold=JVM Status" >> $SendMailConfig
						echo "Usedpercent=Stopped" >> $SendMailConfig
						Threshold="JVM Status"
						Usedpercent="Stopped"
						
						Message="$AppName - Self Heal - $JVMName JVM under $(dirname $GCSysLogFile) is not running currently"
						
						StpCnt=0
						if [ ! -f "$StopJVMMonitor" ]
						then
						
							echo "$ddate | $Action1" > $StopJVMMonitor
							StpCnt=1
						fi
						
						
						CheckstopCnt=`wc -l $StopJVMMonitor| awk '{print $1}'`

                        if [ $CheckstopCnt -lt $StopJVMAlertCount ]
                        then
						
							if [ $StpCnt -eq 0 ]
							then
								echo "$ddate | $Action1" >> $StopJVMMonitor
							fi
							
							Action1="JVM not running"
							echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
							$EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
							
						else
							
							Action1="JVM not running"
							echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
							echo "$ddate | $Action1" >> $StopJVMMonitor
							
						fi
			
											
						
				
					else
					
						if [ -f "$StopJVMMonitor" ]
						then
							rm -f $StopJVMMonitor
							
							Action1="$JVMName JVM on $(dirname $GCSysLogFile) is Started Now"
							
							echo "Action1=$Action1" >> $SendMailConfig
							Monitor="IBM Websphere"
							echo "Monitor=$Monitor" >> $SendMailConfig
							echo "Threshold=JVM Status" >> $SendMailConfig
							echo "Usedpercent=Started" >> $SendMailConfig
							Threshold="JVM Status"
							Usedpercent="Started"
							
							Message="$AppName - Self Heal - $JVMName JVM under $(dirname $GCSysLogFile) is Started Now"
							echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|No Action taken|"
							$EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
							
						fi
					
					
						
						rm -f $ClusterSharedPath2
						initialCnt=0
						if [ ! -f "$LastRunOOM" ]
						then
							echo $initialCnt > $LastRunOOM
						fi
						
						if [ ! -f "$LastRunHeap" ]
						then
							echo $initialCnt > $LastRunHeap
						fi
						
						if [ ! -f "$LastRunHungThread" ]
						then
							echo $initialCnt > $LastRunHungThread
						fi
						
						
						
						RecycleStat=0
						
						if [ -z "$ScriptToRun" ]
						then
								
								ProcessOutOfMemory
								
								
								if [ $RecycleStat -lt 1 ]
								then
									ProcessHungThread
								fi
								
								
								if [ $RecycleStat -lt 1 ]
								then
								
									if [ $GCFileNotUpdated -ge 1 ]
									then
										Usedpercent=""
										echo "GCLogFile is not updated from more than 2 days" >> $LogFile
										Action1="GC log is older than 2 days"
                                        echo "Action1=$Action1" >> $SendMailConfig
										echo "Threshold=$UsageWarning3" >> $SendMailConfig
										echo "Usedpercent=$Usedpercent" >> $SendMailConfig
										Usedpercent=$Usedpercent
										Threshold=$UsageWarning3
										Monitor="Heap Memory (IBM Websphere)"
										echo "Monitor=$Monitor" >> $SendMailConfig
										Message="$AppName - Self Heal - $JVMName JVM $GCLogFilePath is not updated from more than 2 days"
										echo "$ddate|$Serverhostname|$AppName|$JVMName|$Monitor|$Threshold|$Usedpercent|$Action1|GCLogFile older than 2 days|"
										#$EmailScript "mailvignesh@gmail.com" "$RegularAlertRecipients" "$Message" "$SendMailConfig"
	
									else
									
										ProcessHeapMemory
									
									fi
								
								fi
								
				
						elif [ $ScriptToRun == "HeapMemory" ]
						then
				
								ProcessHeapMemory
				
						elif [ $ScriptToRun == "HungThread" ]
						then
				
								ProcessHungThread
								
						elif [ $ScriptToRun == "OutOfMemory" ]
						then
								
								ProcessOutOfMemory
						
						else
				
								echo "Wrong scrip specified" >> $LogFile
				
						fi
				fi
		
		fi
		
		
		echo "==============END================" >> $LogFile
		echo " " >> $LogFile
		
		
	
	rm -f $LastRunOOM
	echo $foundLN >> $LastRunOOM
	rm -f $LastRunHungThread
	echo $currfoundLN >> $LastRunHungThread
	rm -f $LastRunHeap
	echo $currfoundLNHeap >> $LastRunHeap
	rm -f $SendMailConfig
	rm -f $ProcCheck
	#rm -f $ClusterSharedPath1	
	
	k=$(( $k + 1 ))
	
	#find $ScriptLogFile -type f -name "*.log" -mtime +5 -exec rm -f {} \;
	done
	
i=$(( $i + 1 ))	
done


rm -f $ProcCheck
#rm -f $ClusterSharedPath1
find $ScriptLogFile -type f -name "*.log" -mtime +7 -exec rm -f {} \;
find $StatDir -type f -name "*.status" -mtime +2 -exec rm -f {} \;
find $StatDir -type f -name "*.out" -mtime +2 -exec rm -f {} \;


exit
exit
