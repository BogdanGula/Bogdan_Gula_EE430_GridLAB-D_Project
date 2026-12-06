# Bogdan_Gula_EE430_GridLAB-D_Project
GridLAB-D Project Fall26

GridLAB-D Version: v5.3.0 (https://github.com/gridlab-d/gridlab-d/releases/download/v5.3.0/GridLAB-D-5.3.0-Windows.zip)  

************************************************ 
                  Task_1 
************************************************

GLM files: Task_1_BG_IEEE_Node_4_Feeder.glm
Command: 	gridlabd.exe Task_1_BG_IEEE_Node_4_Feeder.glm

House profiles used:
  House #1: house_profile_1.csv
  House #2: house_profile_2.csv
  House #3: house_profile_3.csv

Water heater profiles used:
  House #1: water_draw.csv
  House #2: water_draw.csv
  House #2: water_draw.csv

Use Python Scripts inside Task_1 to process the data and generate figures/graphs 

************************************************ 
                    Task_2 
************************************************ 

GLM files: Task_2_BG_IEEE_Node_4_Feeder.glm
Command: 	gridlabd.exe Task_2_BG_IEEE_Node_4_Feeder.glm

object triplex_load {
	phases CS;
	name house_1;
	parent meter_house_1;
	nominal_voltage 120.0;

// ZIP Fractions (Case 1)
    //power_fraction_12     1.00;
    //current_fraction_12   0.00;
    //impedance_fraction_12 0.00;
// ZIP Fractions (Case 2)
	//power_fraction_12     0.00;
    //current_fraction_12   1.00;
    //impedance_fraction_12 0.00;
// ZIP Fractions (Case 3)
    //power_fraction_12     0.00;
    //current_fraction_12   0.00;
    //impedance_fraction_12 1.00;
// ZIP Fractions (Case 4)
    power_fraction_12     0.30;
    current_fraction_12   0.30;
    impedance_fraction_12 0.40;	


//	file "Task_3_outputs/Case_1_transformer.csv";
//	file "Task_3_outputs/Case_2_transformer.csv";
//	file "Task_3_outputs/Case_3_transformer.csv";
	file "Task_3_outputs/Case_4_transformer.csv";


************************************************ 
                    Task_3 
************************************************ 

GLM files: Task_3_BG_IEEE_Node_4_Feeder.glm
Command: 	gridlabd.exe Task_3_BG_IEEE_Node_4_Feeder.glm

object transformer_configuration {
	name PoleTop;
	connect_type SINGLE_PHASE_CENTER_TAPPED;
	power_rating 10; 			// My candidate rating in kVA (45, 40, 35, 30, 25, 20, 15, then I tested 10)
	powerC_rating 10;			// Must match power_rating for Phase C center-tapped
	primary_voltage 2400;
	secondary_voltage 120;
	resistance 0.01;
	reactance 0.06;

















