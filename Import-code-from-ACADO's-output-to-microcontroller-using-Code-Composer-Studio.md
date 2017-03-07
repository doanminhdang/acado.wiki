====== UPLOAD test.c TO MICROCONTROLLER USING "Code Composer Studio" ======

A. GENERATE C CODE WITH ACADO

1. Create folder and copy files:

 - Create a folder inside "~\ACADOtoolkit\examples\code_generation", for example "new160217"
 - Copy "getting_start.cpp" from "~\ACADOtoolkit\examples\code_generation\mpc_mhe" to "new160217"
 - Copy "CMakeList.txt" from "~ACADOtoolkit\examples\code_generation\mpc_mhe\crane_closed_loop" to "new160217"
("getting_start.cpp" is the optimization code, "CMakeList.txt" is list of command for cmake)

2. Edit CMakeList files:

 - Edit "CMakeList.txt" in "new160217" to include following lines (so the "cmake" command will work on "getting_started"):
ACADO_APPLICATION( getting_started getting_started.cpp )
ACADO_COPY_QPOASES_EMBEDDED( export )
 - Edit "CMakeList.txt" in "~\ACADOtoolkit\examples" by adding this line to the ADD_SUBDIRECTORY part (other subdirectory commands can be removed):
ADD_SUBDIRECTORY( ./code_generation/new160217 )

3. Generate "getting start.exe":

 - Use "cygwin", navigate to  "~\ACADOtoolkit\build" and run "cmake .." and "make" consequently.

4. Generate "test.c":

 - Use "cygwin", navigate to "~\ACADOtoolkit\examples\code_generation\new160217" and run "./getting_started"
-> Folder "getting_started_export" is created inside "new160217"; "test.c" can be found there

5. Copy "qpoases" library from "~\ACADOtoolkit\external_packages" into the "getting_started_export" created in previous step.




B. VERIFY C CODE BY GENERATING AND RUNNING test.exe

1. Editting generated codes:

 - Edit "~/ACADOtoolkit/examples/code_generation/new160217/getting_started_export/Makefile" by replacing all "@MODULE_NAME@" with "acado"
 - Edit "~/ACADOtoolkit/examples/code_generation/new160217/getting_started_export/test.c" by replacing "getKKT()" with "acado_getKKT()"

2. Use "cygwin", navigate to "~\ACADOtoolkit\examples\code_generation\new160217\getting_started_export" and run "make" 
-> "test.exe" is generated.

3. Use "cygwin", navigate to "~\ACADOtoolkit\examples\code_generation\new160217\getting_started_export" and execute "./test" to check if the code works properly.




C. UPLOAD PROGRAM TO MICROCONTROLLER USING Code Composer Studio

1. Create a new project in CCS

 - right-click Project Explore -> New -> New CCS Project
 - Set target to the relevant TI device, in this guide, TM4C123GH6PM is used
 - Enter project name
 - "Finish"

2. Copy files and code:

 - Copy file from "~/ACADOtoolkit/examples/code_generation/new160217/getting_started_export/" to the new CCS project folder
 - Copy code from "test.c" to "main.c"
 - Delete "test.c"

3. Include necessary library paths:

 - right-click Project Explore -> Properties -> Build -> ARM Compiler -> Include Options -> Add dir to #include search path -> Add
Then paste proper library paths to the box.

4. Edit code:

 - Delete matlab-related files: "acado_solver_mex.c", "acado_solver_sfunction.c", "acado_solver_sfunction.h"
 - Disable time by replacing "acado_toc" definition in "acado_auxiliary_functions.c" by:
real_t acado_toc( acado_timer* t )
{
	return 0;
}
 - Replace "clock_gettime(CLOCK_MONOTONIC, &t->tic);" in "acado_auxiliary_functions.c" by:
t->tic=0;
 - Replace:
typedef struct acado_timer_
{
	struct timespec tic;
	struct timespec toc;
} acado_timer;
in "acado_auxiliary_functions.c" by:
typedef struct acado_timer_
{
	float tic;
	float toc;
} acado_timer;
*This step is applied only for QPOASES3 examples:
 - Remove redundant definition lines in "acado_qpoases3_interface.h" (defined in "Constants.h"), to be specific:
//~ #define QPOASES_NVMAX      10
//~ #define QPOASES_NCMAX      10
//~ #define QPOASES_EPS        2.221e-16
-> Uploaded without errors




D. "printf" command:
A common way to probe the process of the microcontroller is to use "printf" after every step of the calculation task.
In CCS, Heap size must be enough to allow "printf" function. Follow these step to change heap size:
- right-click on the project -> Properties -> Build -> ARM Linker -> Basic Options -> Edit Heap size to be "0x400"


