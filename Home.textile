Welcome to the deadlock wiki!



void CallerForMain(int cmdType,char processName, char resourceName );
int isResourceInitialized = 0;


/*
removeProcessFromRequestQueues() removes the node identified by removedProcessName from the list, it call findNode()
to search if the Process want to delete is on the list. If FindNode is NULL it quit, else call deleteNode function and
give deleteNode the headPointer of the list. 
*/
void removeProcessFromRequestQueues(Resource *ResourcesArray[], char removedProcessName){
	Node** removedNodePP;																			/*Declaring a double pointer for removeNodePP of type Node*/
	int i=0;																						/*Initializing i to 0*/	
	for(i=0; i<26;i++){																				/*for loop to loop through the Resource Array*/
		if((ResourcesArray[i])->name != '\0'){														/*Checking if Resource name is not equal to '\0'*/
			if( (ResourcesArray[i])->ownedByProcess != '\0'){										/*Checking if headProcess is not equal to \0*/
				if(((ResourcesArray[i])->headProcess) != NULL){										/*Checking if headProcess is not equal to NULL*/
				   removedNodePP = FindNode(&((ResourcesArray[i])->headProcess),removedProcessName);/*Setting the double pointer return by FindNode to removeNode*/

					if(removedNodePP != NULL ){														/*Cheking the double pointer returned by FindNode is not equal NULL*/
						deleteNode(&((ResourcesRadix[i])->headProcess),removedProcessName);			/*Calling delete if the double pointer return not equals to NULL*/
					}
				}


			}
		}

	}
}
/*
passOwnership() takes the ASCII value of the resourceName, put it as an index of the reourceRadix, and pass an owner ship to the
waiting process. If the process was the head of the resource it allocate it back to the default vaule process \0 
*/
void passOwnership(char resourceName){													/*Parse ownership to first comer*/
	Process **newOwnerPP;
	char processName;
	int resourcePos = 25-(90-(int)resourceName);										/*ASCII value*/


	/*Get new owner,if there is a process queueing*/
	if(((ResourcesRadix[resourcePos])->headProcess) != NULL){							/*Make first to to queue, to take this Resource*/
		processName = ((ResourcesRadix[resourcePos])->headProcess)->name;				/*Gets 1st Queing Process */
		newOwnerPP = FindProcess(ppProcesses,processName);								/*Find find queuing process*/

		ResourcesRadix[resourcePos]->ownedByProcess = '\0';								/*Set it to \0*/
		if(newOwnerPP != NULL){
			ResourcesRadix[resourcePos]->ownedByProcess = processName;					/*Take Resource*/
			takeResource(resourceName);													/*Calling takeResource() function*/

			deleteNode(&((ResourcesRadix[resourcePos])->headProcess),processName);		/*Remove new owner from the requesting queue*/
			return;
		}else{

			insertProcessToWait(ResourcesRadix, processName, resourceName);				/*Putting process to waiting queue*/
		}
	}
	else{
		/*printf("**No queue waiting  for this resource\n");*/
		ResourcesRadix[resourcePos]->name = '\0';										/* Clear Resource from existing*/
		ResourcesRadix[resourcePos]->ownedByProcess = '\0';								/*Clear owner of resources on the lis*/
		(ResourcesRadix[resourcePos])->headProcess = NULL;								/*Setting head resource to NULL*/
	}
}

/*
releaseResourceFromProcess() allocate resource to a waiting process, it have 3 helper functions, passOwnership(), FindProcess() and deleteNode()
*/
void releaseResourceFromProcess(char releaseFromProcessName, char resourceName){		/*lpp is the PP to the process about to release*/
	Process **realeaseFromPP;															/*Keeps the PP of the Process to release from*/
	passOwnership(resourceName);

	realeaseFromPP = FindProcess(ppProcesses,releaseFromProcessName);					/*Had to search again,because passOwnership() changes the currentProcess*/

	if(((*realeaseFromPP)->headResource) != NULL) {
		deleteNode(&( ((*realeaseFromPP)->headResource) ), resourceName);				/*Remove the passed previously owned resource*/
	}

}

/*
initializeResourced() creat an array of length 26 and populate each with a memory of type Resource.
*/
void initializeResourced(void){
	int i=0;
	for(i=0; i<26;i++){
		ResourcesRadix[i] = (Resource*) malloc(sizeof(Resource));							/*populating a memory to resource i*/
		ResourcesRadix[i]->name = '\0';														/*Setting a default value for empty resource name*/
		ResourcesRadix[i]->ownedByProcess = '\0';											/*Setting value on index i of resource to \0*/
		ResourcesRadix[i]->headProcess = NULL;
	}
}

/*
kill() terminates the process and releases any resources it has requested.
*/
void kill(Process **killedProcessPP){
	Node *currNode;
	char killedProcessName = (*killedProcessPP)->name;										/*Node-to-be-deleted's value*/
	int i=0;

	if((*killedProcessPP)->headResource != NULL){
		currNode = currProcess->headResource;

		while(currNode->name != '\0'){														/**Release all owned resources**/
			releaseResourceFromProcess((*killedProcessPP)->name,currNode->name);			/*Release this currNode's resource*/
			currNode = currNode->nextNode;													/*Iterate to the next owned resources*/

			if(currNode->name == '\0'){
				break;																		/*break if process name is equal to default value*/
			}
			i++;
		}

		/**To do, Remove this process from all Resource Queues**/
		removeProcessFromRequestQueues(ResourcesRadix,killedProcessName);					/*Calling removeProcessFromRequestQueues*/
	}
	/*Delete the Process*/
	deleteProcess(ppProcesses,currProcess->name);
}
/*
isAlreadyOwing() return 1 if the process is owing some resource or return 0 if it own none.
 */
int isAlreadyOwning(char processName, char resourceName ){

	Resource *currResource;
	int resourcePos = 25-(90-(int)resourceName);											/*ASCII value and casting resource*/
	currResource  = ResourcesRadix[resourcePos];
	if(processName == currResource->ownedByProcess){
		printError();																		/*printing error*/
		return 1;																			/*return 1*/
	}
	return 0;
}

/*
Clear() clear everything on the list.
*/
void clear(Process **lpp){
	Process *lp;
	int i=0, len=0;
	len = LengthProcess(ppProcesses) ;														/*Taking the length of the list*/

	lp = (*lpp);
	while( (lp) != NULL){
		/*kill(&(lp));*/
		CallerForMain(3,(char)(lp->name), '\0');											/*Calling function callerForMain*/
		lp = lp->nextProcess;
		i++;
	}

}


/*
 CallerForMAin() execute one of the four commands that are read on the textfile
 *commandTypes: requests<->1, releases<->2 kill<->3  clear<->4
 */
void CallerForMain(int cmdType,char processName, char resourceName ){
	Process **tempPtr;
	int resourcePos=0;

	resourcePos = 25-(90-(int)resourceName);

	if(!isResourceInitialized){													/*Check if resources has been initialized*/
		initializeResourced();
		isResourceInitialized = 1;
	}

	if(cmdType==1){
		tempPtr = FindProcess(ppProcesses,processName);							/*Calling findProcess function*/
		if(tempPtr == NULL){													/*If the Process does not Exist*/
			ppProcesses = insertProcess(ppProcesses, processName) ;				/*Create the Process*/

			if(isAlreadyOwning(processName, resourceName)){						/*Prints Error & Ignores if it already owns a Process*/
				return;
			}
			
			if(ResourcesRadix[resourcePos]->ownedByProcess == '\0'){
				createResource(ResourcesRadix,processName, resourceName );		/*Add if there is no owner*/
				takeResource(resourceName);										/*Allocate a resource to a process*/
				
			}else{
				insertProcessToWait(ResourcesRadix, processName, resourceName);	/*Insert a resource and a process on the list*/
			}
			
		}
		else{
			if(isAlreadyOwning(processName, resourceName)){						/*Checks if the process is already owning a resource */
				return;															
				}
				
			if(ResourcesRadix[resourcePos]->ownedByProcess == '\0'){			/* Check if resources at resourcePos is equals to the default value of process*/  	
				createResource(ResourcesRadix,processName, resourceName );		/*Calling create resource function */
				takeResource(resourceName);
			}else{
				insertProcessToWait(ResourcesRadix, processName, resourceName); /*Calling create resource function*/
			}
		}
	}
	if(cmdType==2){
		tempPtr = FindProcess(ppProcesses,processName);
		if(tempPtr != NULL){

			if(FindNode(&((*tempPtr)->headResource),resourceName) != NULL){		/*Cannot Release something a process does not own*/
				releaseResourceFromProcess((*tempPtr)->name,resourceName);
			}
			else{
				printError();
			}
		}
		else{
			printError();														/*The Process does not exist*/
		}
	}
	if(cmdType==3){																/*killing condition*/
		tempPtr = FindProcess(ppProcesses,processName);
		if(tempPtr != NULL){
			kill(tempPtr);														/*Calling kill*/
		}
		else
			printError();														/*print error*/
	}
	if(cmdType==4){																/*Clear condition*/
		if(ppProcesses != NULL){
			if((*ppProcesses) != NULL){
				clear(ppProcesses);
				initializeResourced();											/*calling initializeResourced*/
			}
			else{
				/*printError();*/												/*Driver does not printError, if the clear command while the lists are empty*/
			}
		}
	}

	
	if(cmdType>=1 && cmdType<=3){												/*Detect DeadLock, Only check after  request,release and kill*/
		/*
		printProcesses(ppProcesses);
		printResources(ResourcesRadix); 
		*/
		Detector();																/*Calling Detector function*/
		return;
	}


}

