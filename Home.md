Welcome to the pyMODI wiki!
----

This pymodi-wiki page contains some test cases that cannot be covered by the unit-tests.
----

### PyMODI (0.7.0) QA-TR (2020-02-05)
----

TC-ID | Outcome | Description | Reproduction Procedure | Expected outcome
----- | ------- | ----------- | --------- | ----------------
**TC-PYMODI-001** | **PASS** | PyMODI(v0.7.0) is refactored to consume less amount of CPU than its prior versions. | 1. Prepare different versions of PyMODI including 0.7.0 version. <br> 2. Prepare a python script which makes use of PyMODI. <br> 3. Connect modi modules that are being used in the prepared script in step 2 to your PC or Mac. <br> 4. Start a tool which inspects the CPU usage, for UNIX systems, `top` is recommended. <br> 5. Run the script with the different versions of PyMODI prepared in the first step. | PyMODI v0.7.0 should require the least amount of CPU among the others.
**TC-PYMODI-002** | **PASS** | PyMODI(v0.7.0) fixed the initialization issue of MODI modules. | 1. Connect any modules including network module to your PC or a Mac. <br> 2. Prepare a python script which makes the use of the modules of your choice in the step above. | When running the prepared python script, IndexError should not arise.
**TC-PYMODI-003** | **PASS** | PyMODI(v0.7.0) recognizes reconnected modules. | 1. Connect any modules including network module to your PC or a Mac. <br> 2. Prepare a python script which makes the use of the modules of your choice in the step above. <br> 3. Start running your script, disconnect and reconnect any module excluding the network module. | When reconnected, the script should print module's updated property values. 
