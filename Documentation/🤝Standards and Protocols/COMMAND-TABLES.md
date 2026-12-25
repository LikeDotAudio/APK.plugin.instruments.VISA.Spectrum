# Command tables

A script made this list from the `.komand` files: 372 entries.
Do not edit by hand.


## `HPE4411A/HPE4411A.komand` — HPE4411A


### set (9)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Marker_X_position` | `:CALCulate:MARKer<marker_number>:X <x_value>` | numeric |  |
| `Set_Reference_Level` | `:DISPlay:WINDow:TRACe:Y:RLEVel <Ref_Level_dBm>` | numeric |  |
| `Span_Frequency` | `:FREQuency:SPAN <hz_value>` | numeric |  |
| `Start_Freq_MHz` | `:FREQuency:STARt <hz_value>` | numeric |  |
| `Stop_Freq_MHz` | `:FREQuency:STOP <hz_value>` | numeric |  |
| `Power_Attenuation` | `:POWer:ATTenuation <Power_Attenuation>` | numeric |  |
| `Resolution_Bandwidth` | `:SENSe:BANDwidth:RESolution <hz_value>` | numeric |  |
| `Video_Bandwidth` | `:SENSe:BANDwidth:VIDeo <hz_value>` | numeric |  |
| `Sweep_Time` | `:SENSe:SWEep:TIME <sweep_time_s>` | numeric |  |

### do (8)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Marker_State_OFF` | `:CALCulate:MARKer<marker_number>:STATe OFF` |  |  |
| `Set_Marker_State_ON` | `:CALCulate:MARKer<marker_number>:STATe ON` |  |  |
| `Set_Input_Auto_Attenuation_OFF` | `:POWer:ATTenuation:AUTO OFF` |  |  |
| `Set_Input_Auto_Attenuation_ON` | `:POWer:ATTenuation:AUTO ON` |  |  |
| `Set_Power_Gain_OFF` | `:POWer:GAIN OFF` |  |  |
| `Set_Power_Gain_ON` | `:POWer:GAIN ON` |  |  |
| `Do_Update_Display` | `:SYSTem:DISPlay:UPDate` |  |  |
| `Do_Power_Cycle` | `:SYSTem:POWer:RESet` |  |  |

### rig (3)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Ref_Level_dBm` | `:DISPlay:WINDow:TRACe:Y:RLEVel <Ref_Level_dBm>;:POWer:RF:ATTenuation <Attenuation_dB>;:POWer:GAIN <Preamp_On>` | numeric |  |
| `freq_start_stop` | `:FREQuency:STARt <start_freq>;:FREQuency:STOP <stop_freq>` | numeric |  |
| `RBW_VBW_Hz` | `:SENSe:BANDwidth:RESolution <rbw_hz_value>;:SENSe:BANDwidth:VIDeo <vbw_hz_value>` | numeric |  |

### nab (8)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `NAB_all_marker_settings` | `:CALCulate:MARKer1:Y?;:CALCulate:MARKer2:Y?;:CALCulate:MARKer3:Y?;:CALCulate:MARKer4:Y?;:CALCulate:MARKer5:Y?;:CALCulate:MARKer6:Y?;:CALCulate:MARKer1:X?;:CALCulate:MARKer2:X?;:CALCulate:MARKer3:X?;:CALCulate:MARKer4:X?;:CALCulate:MARKer5:X?;:CALCulate:MARKer6:X?` |  |  |
| `Get_Reference_Level` | `:DISPlay:WINDow:TRACe:Y:RLEVel?` |  |  |
| `amplitude_settings` | `:DISPlay:WINDow:TRACe:Y:RLEVel?;:POWer:ATTenuation?;:POWer:GAIN?` |  |  |
| `Frequency_settings` | `:FREQuency:STARt?;:FREQuency:STOP?;:FREQuency:CENTer?;:FREQuency:SPAN?` |  |  |
| `Attenuation` | `:POWer:RF:ATTenuation?` |  |  |
| `bandwidth_settings` | `:SENSe:BANDwidth:RESolution?;:SENSe:BANDwidth:VIDeo?;:SENSe:BANDwidth:VIDeo:AUTO?;:INITiate:CONTinuous?;:SENSe:SWEep:TIME?` |  |  |
| `Preamp_State` | `:SENSE:POWer:RF:GAIN:STATe?` |  |  |
| `Get_error_information` | `:SYSTem:ERRor?` |  |  |

## `N9340B/N9340B.komand` — N9340B


### set (145)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Ese` | `*ESE <value>` | integer | yes |
| `Set_Sre` | `*SRE <value>` | integer | yes |
| `Set_Bwidth_Integration` | `BWIDth:INTegration <value>` | unknown | yes |
| `Set_Bwidth_Resolution` | `BWIDth:RESolution <value>` | unknown | yes |
| `Set_Bwidth_Video` | `BWIDth:VIDeo <value>` | unknown | yes |
| `Set_Bwidth_Video_Ratio` | `BWIDth:VIDeo:RATio <value>` | numeric | yes |
| `Set_Calculate_Lline_State` | `:CALCulate:LLINe1:STATe <value>` | bool | yes |
| `Set_Calculate_Lline_State_OFF` | `:CALCulate:LLINe1:STATe OFF` |  | yes |
| `Set_Calculate_Lline_State_ON` | `:CALCulate:LLINe1:STATe ON` |  | yes |
| `Set_Marker_State` | `:CALCulate:MARKer<marker_number>:STATe <state_bool>` | bool |  |
| `Set_Marker_X_position` | `:CALCulate:MARKer<marker_number>:X <hz_value>` | numeric |  |
| `Set_Debug_Ftp_0` | `:DEBug:FTP 0` |  | yes |
| `Set_Debug_Ftp_1` | `:DEBug:FTP 1` |  | yes |
| `Set_Debug_Ftp` | `:DEBug:FTP <state>` | bool | yes |
| `Set_Debug_Remote_Cfile_Delfile` | `:DEBug:REMote:CFILe:DelFile <file_name>` | string | yes |
| `Set_Debug_Remote_Cfile_Writefile` | `:DEBug:REMote:CFILe:WriteFile <file_name>` | string | yes |
| `Set_Demod_Am_State` | `:DEMod:AM:STATe <value>` | bool | yes |
| `Set_Demod_Am_State_OFF` | `:DEMod:AM:STATe OFF` |  | yes |
| `Set_Demod_Am_State_ON` | `:DEMod:AM:STATe ON` |  | yes |
| `Set_Demod_Fm_State` | `:DEMod:FM:STATe <value>` | bool | yes |
| `Set_Demod_Fm_State_OFF` | `:DEMod:FM:STATe OFF` |  | yes |
| `Set_Demod_Fm_State_ON` | `:DEMod:FM:STATe ON` |  | yes |
| `Set_Display_Mode_Brightness` | `:DISPlay:MODE:BRIGhtness <value>` | unknown | yes |
| `Set_Reference_Level` | `:DISPlay:WINDow:TRACe:Y:RLEVel <dbm_value>` | numeric |  |
| `Set_Scale_Pdivision` | `:DISPlay:WINDow:TRACe:Y:SCALe:PDIVision <value>` | unknown | yes |
| `Set_Scale_Rlevel_Offset` | `:DISPlay:WINDow:TRACe:Y:SCALe:RLEVel:OFFSet <value>` | numeric | yes |
| `Set_Scale_Spacing` | `:DISPlay:WINDow:TRACe:Y:SCALe:SPACing <value>` | unknown | yes |
| `Set_Fcount_State` | `FCOunt:STATe <value>` | bool | yes |
| `Set_Fcount_State_OFF` | `FCOunt:STATe OFF` |  | yes |
| `Set_Fcount_State_ON` | `FCOunt:STATe ON` |  | yes |
| `Set_Center_Freq_MHz` | `:FREQuency:CENTer <hz_value>` | numeric |  |
| `Set_Span_Frequency` | `:FREQuency:SPAN <hz_value>` | numeric |  |
| `Set_Start_Freq_MHz` | `:FREQuency:STARt <hz_value>` | numeric |  |
| `Set_Stop_Freq_MHz` | `:FREQuency:STOP <hz_value>` | numeric |  |
| `Set_Continuous_Mode` | `:INITiate:CONTinuous <state_bool>` | bool |  |
| `Set_Continuous_Mode_OFF` | `:INITiate:CONTinuous OFF` |  | yes |
| `Set_Continuous_Mode_ON` | `:INITiate:CONTinuous ON` |  | yes |
| `Set_Instrument_Measure` | `:INSTrument:MEASure <value>` | enum | yes |
| `Set_Instrument_Measure_ACPR` | `:INSTrument:MEASure ACPR` |  | yes |
| `Set_Instrument_Measure_CHP` | `:INSTrument:MEASure CHP` |  | yes |
| `Set_Instrument_Measure_OBW` | `:INSTrument:MEASure OBW` |  | yes |
| `Set_Instrument_Measure_SEM` | `:INSTrument:MEASure SEM` |  | yes |
| `Set_Instrument_Select` | `:INSTrument:SELect <value>` | enum | yes |
| `Set_Instrument_Select_DAN` | `:INSTrument:SELect DAN` |  | yes |
| `Set_Instrument_Select_POW` | `:INSTrument:SELect POW` |  | yes |
| `Set_Instrument_Select_SA` | `:INSTrument:SELect SA` |  | yes |
| `Set_Instrument_Select_TGEN` | `:INSTrument:SELect TGEN` |  | yes |
| `Set_Measure_Acpr_Adjacent` | `:MEASure:ACPR:ADJacent <value>` | unknown | yes |
| `Set_Measure_Acpr_Center` | `:MEASure:ACPR:CENTer <value>` | numeric | yes |
| `Set_Measure_Acpr_Main` | `:MEASure:ACPR:MAIN <value>` | unknown | yes |
| `Set_Measure_Acpr_Spacing` | `:MEASure:ACPR:SPACe <value>` | unknown | yes |
| `Set_Measure_Chpower_Center` | `:MEASure:CHPower:CENTer <value>` | numeric | yes |
| `Set_Measure_Chpower_Ibw` | `:MEASure:CHPower:IBW <value>` | unknown | yes |
| `Set_Measure_Chpower_Span` | `:MEASure:CHPower:SPAN <value>` | numeric | yes |
| `Set_Measure_Obw_Method` | `:MEASure:OBW:METHod <value>` | enum | yes |
| `Set_Measure_Obw_Method_PERC` | `:MEASure:OBW:METHod PERC` |  | yes |
| `Set_Measure_Obw_Method_XDB` | `:MEASure:OBW:METHod XDB` |  | yes |
| `Set_Measure_Obw_Percent` | `:MEASure:OBW:PERCent <value>` | numeric | yes |
| `Set_Measure_Obw_Xdb` | `:MEASure:OBW:XDB <value>` | numeric | yes |
| `Set_Measure_Semask_Average_Count` | `:MEASure:SEMask:AVERage:COUNt <value>` | integer | yes |
| `Set_Measure_Semask_Average_State` | `:MEASure:SEMask:AVERage:STATe <value>` | bool | yes |
| `Set_Measure_Semask_Average_State_OFF` | `:MEASure:SEMask:AVERage:STATe OFF` |  | yes |
| `Set_Measure_Semask_Average_State_ON` | `:MEASure:SEMask:AVERage:STATe ON` |  | yes |
| `Set_Measure_Semask_Carrier_Power` | `:MEASure:SEMask:CARRier:POWer <value>` | unknown | yes |
| `Set_Measure_Semask_Frequency_Center` | `MEASure:SEMask:FREQuency:CENTer <value>` | numeric | yes |
| `Set_Measure_Semask_Frequency_Span` | `:MEASure:SEMask:FREQuency:SPAN <value>` | numeric | yes |
| `Set_Measure_Semask_Offset_List_Frequency_Start` | `:MEASure:SEMask:OFFSet:LIST:FREQuency:STARt <value>` | numeric | yes |
| `Set_Measure_Semask_Offset_List_Start_Absolute` | `:MEASure:SEMask:OFFSet:LIST:STARt:ABSolute <value>` | unknown | yes |
| `Set_Measure_Semask_Offset_List_Start_Rcarrier` | `:MEASure:SEMask:OFFSet:LIST:STARt:RCARrier <value>` | unknown | yes |
| `Set_Measure_Semask_Offset_List_State` | `:MEASure:SEMask:OFFSet:LIST:STATe <value>` | bool | yes |
| `Set_Measure_Semask_Offset_List_State_OFF` | `:MEASure:SEMask:OFFSet:LIST:STATe OFF` |  | yes |
| `Set_Measure_Semask_Offset_List_State_ON` | `:MEASure:SEMask:OFFSet:LIST:STATe ON` |  | yes |
| `Set_Measure_Semask_Offset_List_Sweep` | `:MEASure:SEMask:OFFSet:LIST:SWEeptime <value>` | numeric | yes |
| `Set_Measure_Semask_Offset_List_Test` | `:MEASure:SEMask:OFFSet:LIST:TEST <value>` | unknown | yes |
| `Set_Measure_Semask_Sweep` | `:MEASure:SEMask:SWEeptime <value>` | numeric | yes |
| `Set_Power_Attenuation` | `:POWer:ATTenuation <db_value>` | numeric |  |
| `Set_Sense_Frequency_Center` | `SENS:FREQ:CENT <value>` | enum | yes |
| `Set_Sense_Frequency_Center_DOWN` | `SENS:FREQ:CENT DOWN` |  | yes |
| `Set_Sense_Frequency_Center_UP` | `SENS:FREQ:CENT UP` |  | yes |
| `Set_Sense_Frequency_Span` | `SENS:FREQ:SPAN <value>` | numeric | yes |
| `Set_Sense_Frequency_Start` | `SENS:FREQ:STAR <value>` | numeric | yes |
| `Set_Sense_Frequency_Stop` | `:SENS:FREQ:STOP <value>` | numeric | yes |
| `Set_Averaging` | `:SENSe:AVERage:TRACe<trace_number>:COUNt <count_int>` | numeric |  |
| `Set_Averaging_State` | `:SENSe:AVERage:TRACe<trace_number>:STATe <state_bool>` | bool |  |
| `Set_RBW` | `:SENSe:BANDwidth:RESolution <hz_value>` | numeric |  |
| `Set_RBW_Auto` | `:SENSe:BANDwidth:RESolution:AUTO <state_bool>` | bool |  |
| `Set_RBW_Auto_OFF` | `:SENSe:BANDwidth:RESolution:AUTO OFF` |  | yes |
| `Set_RBW_Auto_ON` | `:SENSe:BANDwidth:RESolution:AUTO ON` |  | yes |
| `Set_VBW` | `:SENSe:BANDwidth:VIDeo <hz_value>` | numeric |  |
| `Set_VBW_Auto` | `:SENSe:BANDwidth:VIDeo:AUTO <state_bool>` | bool |  |
| `Set_VBW_Auto_OFF` | `:SENSe:BANDwidth:VIDeo:AUTO OFF` |  | yes |
| `Set_VBW_Auto_ON` | `:SENSe:BANDwidth:VIDeo:AUTO ON` |  | yes |
| `Set_Sense_Frequency_Center_Step_Increment` | `:SENSe:FREQuency:CENTer:STEP:INCRement <value>` | unknown | yes |
| `Set_Sense_Power_Rf_Attenuation` | `:SENSe:POWer:RF:ATTenuation <value>` | numeric | yes |
| `Set_Sense_Power_Rf_Gain_State` | `:SENSe:POWer:RF:GAIN:STATe <value>` | bool | yes |
| `Set_Sense_Power_Rf_Gain_State_OFF` | `:SENSe:POWer:RF:GAIN:STATe OFF` |  | yes |
| `Set_Sense_Power_Rf_Gain_State_ON` | `:SENSe:POWer:RF:GAIN:STATe ON` |  | yes |
| `Set_Sense_Sweep_Tdmode` | `:SENSe:SWEep:TDMode <value>` | unknown | yes |
| `Set_Sweep_time` | `:SENSe:SWEep:TIME <s_value>` | numeric |  |
| `Set_Sweep_time_Auto` | `:SENSe:SWEep:TIME:AUTO <state_bool>` | bool |  |
| `Set_Sweep_time_Auto_OFF` | `:SENSe:SWEep:TIME:AUTO OFF` |  | yes |
| `Set_Sweep_time_Auto_ON` | `:SENSe:SWEep:TIME:AUTO ON` |  | yes |
| `Set_System_Channel` | `:SYSTem:CHANnel <value>` | bool | yes |
| `Set_System_Channel_OFF` | `:SYSTem:CHANnel OFF` |  | yes |
| `Set_System_Channel_ON` | `:SYSTem:CHANnel ON` |  | yes |
| `Set_System_Configure_Port` | `:SYSTem:CONFigure:PORT <value>` | enum | yes |
| `Set_System_Configure_Port_REF` | `:SYSTem:CONFigure:PORT REF` |  | yes |
| `Set_System_Configure_Port_TRIG` | `:SYSTem:CONFigure:PORT TRIG` |  | yes |
| `Set_System_Date` | `:SYSTem:DATE <value>` | unknown | yes |
| `Set_System_Time` | `:SYSTem:TIME <value>` | numeric | yes |
| `Set_Tgenerator_Amplitude` | `:TGENerator:AMPLitude <value>` | unknown | yes |
| `Set_Tgenerator_Amplitude_State` | `:TGENerator:AMPLitude:STATe <value>` | bool | yes |
| `Set_Tgenerator_Amplitude_State_OFF` | `:TGENerator:AMPLitude:STATe OFF` |  | yes |
| `Set_Tgenerator_Amplitude_State_ON` | `:TGENerator:AMPLitude:STATe ON` |  | yes |
| `Set_Tgenerator_Amplitude_Step` | `:TGENerator:AMPLitude:STEP <value>` | integer | yes |
| `Set_Tgenerator_Normalize_Level` | `:TGENerator:NORMalize:LEVel <value>` | numeric | yes |
| `Set_Tgenerator_Normalize_Posn` | `:TGENerator:NORMalize:POSN <value>` | numeric | yes |
| `Set_Tgenerator_Normalize_State` | `:TGENerator:NORMalize:STATe <value>` | bool | yes |
| `Set_Tgenerator_Normalize_State_OFF` | `:TGENerator:NORMalize:STATe OFF` |  | yes |
| `Set_Tgenerator_Normalize_State_ON` | `:TGENerator:NORMalize:STATe ON` |  | yes |
| `Set_Tgenerator_Normalize_Trace` | `:TGENerator:NORMalize:TRACe <value>` | block | yes |
| `Set_Trace_Format` | `:TRACe:FORMat <value>` | enum | yes |
| `Set_Trace_Format_ASC` | `:TRACe:FORMat ASC` |  | yes |
| `Set_Trace_Format_REAL` | `:TRACe:FORMat REAL` |  | yes |
| `Set_Trace_Mode` | `:TRACe<trace_number>:MODE <mode_string>` | enum |  |
| `Set_Trigger_Sequence_Delaytime` | `:TRIGger:SEQuence:DELaytime <value>` | numeric | yes |
| `Set_Trigger_Sequence_External_Slope` | `:TRIGger:SEQuence:EXTernal1:SLOPe <value>` | enum | yes |
| `Set_Trigger_Sequence_External_Slope_NEG` | `:TRIGger:SEQuence:EXTernal1:SLOPe NEG` |  | yes |
| `Set_Trigger_Sequence_External_Slope_POS` | `:TRIGger:SEQuence:EXTernal1:SLOPe POS` |  | yes |
| `Set_Trigger_Sequence_Source` | `:TRIGger:SEQuence:SOURce <value>` | enum | yes |
| `Set_Trigger_Sequence_Source_EXT` | `:TRIGger:SEQuence:SOURce EXT` |  | yes |
| `Set_Trigger_Sequence_Source_IMM` | `:TRIGger:SEQuence:SOURce IMM` |  | yes |
| `Set_Trigger_Sequence_Source_VID` | `:TRIGger:SEQuence:SOURce VID` |  | yes |
| `Set_Trigger_Sequence_Video_Level` | `:TRIGger:SEQuence:VIDeo:LEVel <value>` | numeric | yes |
| `Set_Unit_Power` | `UNIT:POW <value>` | enum | yes |
| `Set_Unit_Power_A` | `UNIT:POW A` |  | yes |
| `Set_Unit_Power_DBM` | `UNIT:POW DBM` |  | yes |
| `Set_Unit_Power_DBMV` | `UNIT:POW DBMV` |  | yes |
| `Set_Unit_Power_DBUA` | `UNIT:POW DBUA` |  | yes |
| `Set_Unit_Power_DBUV` | `UNIT:POW DBUV` |  | yes |
| `Set_Unit_Power_V` | `UNIT:POW V` |  | yes |
| `Set_Unit_Power_W` | `UNIT:POW W` |  | yes |
| `Set_Unit_Power_Emf` | `:UNIT:POWer:EMF <value>` | bool | yes |
| `Set_Unit_Power_Emf_OFF` | `:UNIT:POWer:EMF OFF` |  | yes |
| `Set_Unit_Power_Emf_ON` | `:UNIT:POWer:EMF ON` |  | yes |

### do (53)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Do_Cls` | `*CLS` |  | yes |
| `Do_Opc` | `*OPC` |  | yes |
| `Reset_Device` | `*RST` |  | yes |
| `Do_Trg` | `*TRG` |  | yes |
| `Do_Wai` | `*WAI` |  | yes |
| `Do_Calibration_Source_State` | `CAL:SOUR:STAT` |  | yes |
| `Do_Calculate_Marker_Phn` | `CALC:MARK1:PHN` |  | yes |
| `Do_Calculate_Marker_Mode` | `CALC:MARK:MODE` |  | yes |
| `Do_Calculate_Marker_Peak_Exc` | `CALC:MARK:PEAK:EXC` |  | yes |
| `Do_Calculate_Marker_Peak_Thr` | `CALC:MARK:PEAK:THR` |  | yes |
| `Do_Calculate_Marker_Peak_Thr_State` | `CALC:MARK:PEAK:THR:STAT` |  | yes |
| `Do_Calculate_Phn_Offset` | `CALC:PHN:OFFS` |  | yes |
| `Do_Calculate_Lline_Buzzer_Statoff` | `:CALCulate:LLINe1:BUZZer:STATe OFF` |  | yes |
| `Do_Calculate_Lline` | `:CALCulate:LLINe<n>` |  | yes |
| `Do_Calculate_Marker_Fcount` | `:CALCulate:MARKer1:FCOunt` |  | yes |
| `Set_All_Markers_State_ON` | `:CALCulate:MARKer1:STATe ON;:CALCulate:MARKer2:STATe ON;:CALCulate:MARKer3:STATe ON;:CALCulate:MARKer4:STATe ON;:CALCulate:MARKer5:STATe ON;:CALCulate:MARKer6:STATe ON` |  |  |
| `Set_All_Markers_State_OFF` | `:CALCulate:MARKer:AOFF` |  |  |
| `Do_Calculate_Marker` | `:CALCulate:MARKer<n>` |  | yes |
| `Do_Display_Window_Trace` | `:DISPlay:WINDow:TRACe` |  | yes |
| `Do_Initiate_Continuous` | `:INITiate:IMMediate` |  |  |
| `Do_Measure_Semask_Bandwidth_Integration` | `:MEAS:SEM:BAND:INT` |  | yes |
| `Do_Measure_Semask_Bwidth` | `MEAS:SEM:BWID` |  | yes |
| `Do_Measure_Semask_Bwidth_Integration` | `:MEAS:SEM:BWID:INT` |  | yes |
| `Do_Measure_Semask_Offset_List_Stop_Absolute` | `:MEAS:SEM:OFFS:LIST:STOP:ABS` |  | yes |
| `Do_Measure_Semask_Offset_List_Stop_Rcarrier` | `:MEAS:SEM:OFFS:LIST:STOP:RCAR` |  | yes |
| `Do_Measure_Semask_Bandwidth` | `:MEASure:SEMask:BANDwidth` |  | yes |
| `Do_Measure_Semask_Marker` | `MEASure:SEMask:MARKer<n>` |  | yes |
| `Do_Measure_Semask_Offset_List_Bandwidth` | `MEASure:SEMask:OFFSet:LIST:BAND` |  | yes |
| `Do_Measure_Semask_Offset_List_Stop_Absolute_Cou` | `:MEASure:SEMask:OFFSet:LIST:STOP:ABSolute:COU` |  | yes |
| `Do_Measure_Semask_Offset_List_Stop_Rcarrier_Cou` | `:MEASure:SEMask:OFFSet:LIST:STOP:RCARrier:COU` |  | yes |
| `Set_Input_Auto_Attenuation_OFF` | `:POWer:ATTenuation:AUTO OFF` |  |  |
| `Set_Input_Auto_Attenuation_ON` | `:POWer:ATTenuation:AUTO ON` |  |  |
| `Set_Power_Gain_OFF` | `:POWer:GAIN OFF` |  |  |
| `Set_High_Sensitivity_OFF` | `:POWer:GAIN OFF;:POWer:ATTenuation 10` |  |  |
| `Set_Power_Gain_ON` | `:POWer:GAIN ON` |  |  |
| `Set_High_Sensitivity_ON` | `:POWer:GAIN ON;:POWer:ATTenuation 0` |  |  |
| `Do_Sense_Average` | `:SENSe:AVERage` |  | yes |
| `Do_Sense_Average_Trace` | `:SENSe:AVERage:TRACe<n>` |  | yes |
| `Do_Sense_Bandwidth` | `:SENSe:BANDwidth` |  | yes |
| `Do_Sense_Detector` | `:SENSe:DETector` |  | yes |
| `Do_Sense_Detector_Funcneg` | `:SENSe:DETector:FUNCtion:NEGative` |  | yes |
| `Do_Sense_Frequency` | `:SENSe:FREQuency` |  | yes |
| `Do_Sense_Frequency_Span_Full` | `:SENSe:FREQuency:SPAN:FULL` |  | yes |
| `Do_Sense_Frequency_Span_Previous` | `:SENSe:FREQuency:SPAN:PREVious` |  | yes |
| `Do_Sense_Frequency_Span_Zero` | `:SENSe:FREQuency:SPAN:ZERO` |  | yes |
| `Do_Sense_Power` | `:SENSe:POWer` |  | yes |
| `Do_Sense_Sweep` | `:SENSe:SWEep` |  | yes |
| `Update_Display` | `:SYSTem:DISPlay:UPDate` |  |  |
| `Do_System_File_Save` | `:SYSTem:FILE:SAVE` |  | yes |
| `Power_Cycle` | `:SYSTem:POWer:RESet` |  |  |
| `Do_System_Preset` | `:SYSTem:PRESet` |  | yes |
| `Do_Tgenerator_Amplitude_Offset` | `:TGENerator:AMPLitude:OFFSet` |  | yes |
| `Do_Tgenerator_Normalize_Ref` | `:TGENerator:NORMalize:REF` |  | yes |

### rig (3)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Ref_Level_dBm` | `:DISPlay:WINDow:TRACe:Y:RLEVel <Ref_Level_dBm>;:POWer:RF:ATTenuation <Attenuation_dB>;:POWer:GAIN <Preamp_On>` | numeric |  |
| `freq_start_stop` | `:FREQuency:STARt <start_freq>;:FREQuency:STOP <stop_freq>` | numeric |  |
| `RBW_VBW_Hz` | `:SENSe:BANDwidth:RESolution <rbw_hz_value>;:SENSe:BANDwidth:VIDeo <vbw_hz_value>` | numeric |  |

### nab (115)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Get_Ese` | `*ESE?` |  | yes |
| `Get_Esr` | `*ESR?` |  | yes |
| `Read_IDN` | `*IDN?` |  | yes |
| `Get_Opc` | `*OPC?` |  | yes |
| `Get_Sre` | `*SRE?` |  | yes |
| `Get_Stb` | `*STB?` |  | yes |
| `Get_Tst` | `*TST?` |  | yes |
| `Get_Bwidth_Integration` | `BWIDth:INTegration?` |  | yes |
| `Get_Bwidth_Resolution` | `BWIDth:RESolution?` |  | yes |
| `Get_Bwidth_Video_Ratio` | `BWIDth:VIDeo:RATio?` |  | yes |
| `Get_Bwidth_Video` | `BWIDth:VIDeo?` |  | yes |
| `Get_Calculate_Lline_Buzzer_State` | `:CALCulate:LLINe1:BUZZer:STATe?` |  | yes |
| `Get_Calculate_Lline_State` | `:CALCulate:LLINe1:STATe?` |  | yes |
| `marker_states` | `:CALCulate:MARKer1:STATe?;:CALCulate:MARKer2:STATe?;:CALCulate:MARKer3:STATe?;:CALCulate:MARKer4:STATe?;:CALCulate:MARKer5:STATe?;:CALCulate:MARKer6:STATe?` |  |  |
| `marker_all` | `:CALCulate:MARKer1:STATe?;:CALCulate:MARKer2:STATe?;:CALCulate:MARKer3:STATe?;:CALCulate:MARKer4:STATe?;:CALCulate:MARKer5:STATe?;:CALCulate:MARKer6:STATe?;:CALCulate:MARKer1:X?;:CALCulate:MARKer2:X?;:CALCulate:MARKer3:X?;:CALCulate:MARKer4:X?;:CALCulate:MARKer5:X?;:CALCulate:MARKer6:X?;:CALCulate:MARKer1:Y?;:CALCulate:MARKer2:Y?;:CALCulate:MARKer3:Y?;:CALCulate:MARKer4:Y?;:CALCulate:MARKer5:Y?;:CALCulate:MARKer6:Y?` |  |  |
| `all_marker_settings` | `:CALCulate:MARKer1:Y?;:CALCulate:MARKer2:Y?;:CALCulate:MARKer3:Y?;:CALCulate:MARKer4:Y?;:CALCulate:MARKer5:Y?;:CALCulate:MARKer6:Y?;:CALCulate:MARKer1:X?;:CALCulate:MARKer2:X?;:CALCulate:MARKer3:X?;:CALCulate:MARKer4:X?;:CALCulate:MARKer5:X?;:CALCulate:MARKer6:X?` |  |  |
| `Get_Debug_Ftp` | `:DEBug:FTP?` |  | yes |
| `Get_Debug_Nfl_Available` | `:DEBug:NFL:AVAilable?` |  | yes |
| `Get_Debug_Remote_Dmarker` | `:DEBug:REMote DMARker` |  | yes |
| `Get_Debug_Remote_File` | `:DEBug:REMote FILe` |  | yes |
| `Get_Debug_Remote_Next` | `:DEBug:REMote NEXT` |  | yes |
| `Get_Debug_Remote_Pmarker` | `:DEBug:REMote PMARker` |  | yes |
| `Get_Debug_Remote_Ptrace` | `:DEBug:REMote PTRACe` |  | yes |
| `Get_Debug_Remote_State` | `:DEBug:REMote STATE` |  | yes |
| `Get_Debug_Remote_Trace` | `:DEBug:REMote TRACe<trace_number>` |  | yes |
| `Get_Debug_Remote_Cfile_Cancel` | `:DEBug:REMote:CFILe:Cancel` |  | yes |
| `Get_Debug_Remote_Cfile_Delfile_Status` | `:DEBug:REMote:CFILe:DelFile?` |  | yes |
| `Get_Debug_Remote_Cfile_Readfile` | `:DEBug:REMote:CFILe:ReadFILe <file_name>` | string | yes |
| `Get_Debug_Remote_Cfile_Readfile_Next` | `:DEBug:REMote:CFILe:ReadFILe:Next` |  | yes |
| `Get_Debug_Remote_Cfile_Writefile_Status` | `:DEBug:REMote:CFILe:WriteFile?` |  | yes |
| `Get_Demod_Am_State` | `:DEMod:AM:STATe?` |  | yes |
| `Get_Demod_Fm_State` | `:DEMod:FM:STATe?` |  | yes |
| `Get_Display_Mode_Brightness` | `:DISPlay:MODE:BRIGhtness?` |  | yes |
| `Reference_Level` | `:DISPlay:WINDow:TRACe:Y:RLEVel?` |  |  |
| `amplitude_settings` | `:DISPlay:WINDow:TRACe:Y:RLEVel?;:POWer:ATTenuation?;:POWer:GAIN?` |  |  |
| `Get_Scale_Pdivision` | `:DISPlay:WINDow:TRACe:Y:SCALe:PDIVision?` |  | yes |
| `Get_Scale_Rlevel_Offset` | `:DISPlay:WINDow:TRACe:Y:SCALe:RLEVel:OFFSet?` |  | yes |
| `Get_Scale_Spacing` | `:DISPlay:WINDow:TRACe:Y:SCALe:SPACing?` |  | yes |
| `Get_Fcount_State` | `FCOunt:STATe?` |  | yes |
| `Frequency_settings` | `:FREQuency:STARt?;:FREQuency:STOP?;:FREQuency:CENTer?;:FREQuency:SPAN?` |  |  |
| `Get_Instrument_Measure` | `:INSTrument:MEASure?` |  | yes |
| `Get_Instrument_Select` | `:INSTrument:SELect?` |  | yes |
| `Get_Measure_Acpr_Adjacent` | `:MEASure:ACPR:ADJacent?` |  | yes |
| `Get_Measure_Acpr_Center` | `:MEASure:ACPR:CENTer?` |  | yes |
| `Get_Measure_Acpr_Lpower` | `:MEASure:ACPR:LPOWer?` |  | yes |
| `Get_Measure_Acpr_Lratio` | `:MEASure:ACPR:LRATio?` |  | yes |
| `Get_Measure_Acpr_Main` | `:MEASure:ACPR:MAIN?` |  | yes |
| `Get_Measure_Acpr_Mpower` | `:MEASure:ACPR:MPOWer?` |  | yes |
| `Get_Measure_Acpr_Spacing` | `:MEASure:ACPR:SPACe?` |  | yes |
| `Get_Measure_Acpr_Upower` | `:MEASure:ACPR:UPOWer?` |  | yes |
| `Get_Measure_Acpr_Uratio` | `:MEASure:ACPR:URATio?` |  | yes |
| `Get_Measure_Chpower_Center` | `:MEASure:CHPower:CENTer?` |  | yes |
| `Get_Measure_Chpower_Chpower` | `:MEASure:CHPower:CHPower?` |  | yes |
| `Get_Measure_Chpower_Density` | `:MEASure:CHPower:DENSity?` |  | yes |
| `Get_Measure_Chpower_Ibw` | `:MEASure:CHPower:IBW?` |  | yes |
| `Get_Measure_Chpower_Span` | `:MEASure:CHPower:SPAN?` |  | yes |
| `Get_Measure_Chpower` | `:MEASure:CHPower?` |  | yes |
| `Get_Measure_Obw_Method` | `:MEASure:OBW:METHod?` |  | yes |
| `Get_Measure_Obw_Percent` | `:MEASure:OBW:PERCent?` |  | yes |
| `Get_Measure_Obw_Xdb` | `:MEASure:OBW:XDB?` |  | yes |
| `Get_Measure_Semask_Average_Count` | `:MEASure:SEMask:AVERage:COUNt?` |  | yes |
| `Get_Measure_Semask_Average_State` | `:MEASure:SEMask:AVERage:STATe?` |  | yes |
| `Get_Measure_Semask_Carrier_Power` | `:MEASure:SEMask:CARRier:POWer?` |  | yes |
| `Get_Measure_Semask_Frequency_Center` | `MEASure:SEMask:FREQuency:CENTer?` |  | yes |
| `Get_Measure_Semask_Frequency_Span` | `:MEASure:SEMask:FREQuency:SPAN?` |  | yes |
| `Get_Measure_Semask_Offset_List_Frequency_Start` | `:MEASure:SEMask:OFFSet:LIST:FREQuency:STARt?` |  | yes |
| `Get_Measure_Semask_Offset_List_Frequency_Stop` | `:MEASure:SEMask:OFFSet:LIST:FREQuency:STOP?` |  | yes |
| `Get_Measure_Semask_Offset_List_Start_Absolute` | `:MEASure:SEMask:OFFSet:LIST:STARt:ABSolute?` |  | yes |
| `Get_Measure_Semask_Offset_List_Start_Rcarrier` | `:MEASure:SEMask:OFFSet:LIST:STARt:RCARrier?` |  | yes |
| `Get_Measure_Semask_Offset_List_State` | `:MEASure:SEMask:OFFSet:LIST:STATe?` |  | yes |
| `Get_Measure_Semask_Offset_List_Sweep` | `:MEASure:SEMask:OFFSet:LIST:SWEeptime?` |  | yes |
| `Get_Measure_Semask_Offset_List_Test` | `:MEASure:SEMask:OFFSetn:LIST:TEST?` |  | yes |
| `Get_Measure_Semask_Sweep` | `:MEASure:SEMask:SWEeptime?` |  | yes |
| `Attenuation` | `:POWer:RF:ATTenuation?` |  |  |
| `Get_Averaging` | `:SENSe:AVERage:TRACe<trace_number>:COUNt?` |  |  |
| `Get_Averaging_State` | `:SENSe:AVERage:TRACe<trace_number>:STATe?` |  |  |
| `bandwidth_settings` | `:SENSe:BANDwidth:RESolution?;:SENSe:BANDwidth:VIDeo?;:SENSe:BANDwidth:VIDeo:AUTO?;:INITiate:CONTinuous?;:SENSe:SWEep:TIME?` |  |  |
| `Get_Sense_Detector_Function` | `:SENSe:DETector:FUNCtion?` |  | yes |
| `Get_Sense_Frequency_Center_Step_Increment` | `:SENSe:FREQuency:CENTer:STEP:INCRement?` |  | yes |
| `Get_Sense_Frequency_Center` | `:SENSe:FREQuency:CENTer?` |  | yes |
| `Get_Sense_Frequency_Span` | `:SENSe:FREQuency:SPAN?` |  | yes |
| `Get_Sense_Frequency_Start` | `:SENSe:FREQuency:STARt?` |  | yes |
| `Get_Sense_Frequency_Stop` | `:SENSe:FREQuency:STOP?` |  | yes |
| `Get_Sense_Power_Rf_Attenuation` | `:SENSe:POWer:RF:ATTenuation?` |  | yes |
| `Get_Sense_Power_Rf_Gain_State` | `:SENSe:POWer:RF:GAIN:STATe?` |  | yes |
| `Preamp_State` | `:SENSE:POWer:RF:GAIN:STATe?` |  |  |
| `Get_Sense_Sweep_Tdmode` | `:SENSe:SWEep:TDMode?` |  | yes |
| `Get_System_Channel` | `:SYSTem:CHANnel?` |  | yes |
| `Get_System_Configure_Port` | `:SYSTem:CONFigure:PORT?` |  | yes |
| `Get_System_Date` | `:SYSTem:DATE?` |  | yes |
| `Get_System_Error_Next` | `:SYSTem:ERRor:NEXT?` |  | yes |
| `error_information` | `:SYSTem:ERRor?` |  |  |
| `Get_System_Time` | `:SYSTem:TIME?` |  | yes |
| `Get_Tgenerator_Amplitude_State` | `:TGENerator:AMPLitude:STATe?` |  | yes |
| `Get_Tgenerator_Amplitude_Step` | `:TGENerator:AMPLitude:STEP?` |  | yes |
| `Get_Tgenerator_Amplitude` | `:TGENerator:AMPLitude?` |  | yes |
| `Get_Tgenerator_Normalize_Level` | `:TGENerator:NORMalize:LEVel?` |  | yes |
| `Get_Tgenerator_Normalize_Posn` | `:TGENerator:NORMalize:POSN?` |  | yes |
| `Get_Tgenerator_Normalize_State` | `:TGENerator:NORMalize:STATe?` |  | yes |
| `Get_Tgenerator_Normalize_Trace` | `:TGENerator:NORMalize:TRACe?` |  | yes |
| `trace_data_1` | `:TRACe1:DATA?;:FREQuency:STARt?;:FREQuency:STOP?` |  |  |
| `trace_data_all` | `:TRACe1:DATA?;:TRACe2:DATA?;:TRACe3:DATA?;:TRACe4:DATA?;:FREQuency:STARt?;:FREQuency:STOP?` |  |  |
| `trace_settings` | `:TRACe1:MODE?;:TRACe2:MODE?;:TRACe3:MODE?;:TRACe4:MODE?;:INITiate:CONTinuous?;:SENSe:AVERage:TRACe1:STATe?;:SENSe:AVERage:TRACe1:COUNt?` |  |  |
| `trace_data_2` | `:TRACe2:DATA?;:FREQuency:STARt?;:FREQuency:STOP?` |  |  |
| `trace_data_234` | `:TRACe2:DATA?;:TRACe3:DATA?;:TRACe4:DATA?;:FREQuency:STARt?;:FREQuency:STOP?` |  |  |
| `trace_data_3` | `:TRACe3:DATA?;:FREQuency:STARt?;:FREQuency:STOP?` |  |  |
| `trace_data_4` | `:TRACe4:DATA?;:FREQuency:STARt?;:FREQuency:STOP?` |  |  |
| `Get_Trace_Format` | `:TRACe:FORMat?` |  | yes |
| `trace_data` | `:TRACe<trace_number>:DATA?;:FREQuency:STARt?;:FREQuency:STOP?` |  |  |
| `Get_Trigger_Sequence_Delaytime` | `:TRIGger:SEQuence:DELaytime?` |  | yes |
| `Get_Trigger_Sequence_External_Slope` | `:TRIGger:SEQuence:EXTernal1:SLOPe?` |  | yes |
| `Get_Trigger_Sequence_Source` | `:TRIGger:SEQuence:SOURce?` |  | yes |
| `Get_Trigger_Sequence_Video_Level` | `:TRIGger:SEQuence:VIDeo:LEVel?` |  | yes |
| `Get_Unit_Power_Emf` | `:UNIT:POWer:EMF?` |  | yes |
| `Get_Unit_Power` | `:UNIT:POWer?` |  | yes |

## `N9342CN/N9342CN.komand` — N9342CN


### set (9)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Marker_X_position` | `:CALCulate:MARKer<marker_number>:X <x_value>` | numeric |  |
| `Set_Reference_Level` | `:DISPlay:WINDow:TRACe:Y:RLEVel <Ref_Level_dBm>` | numeric |  |
| `Span_Frequency` | `:FREQuency:SPAN <hz_value>` | numeric |  |
| `Start_Freq_MHz` | `:FREQuency:STARt <hz_value>` | numeric |  |
| `Stop_Freq_MHz` | `:FREQuency:STOP <hz_value>` | numeric |  |
| `Power_Attenuation` | `:POWer:ATTenuation <Power_Attenuation>` | numeric |  |
| `Resolution_Bandwidth` | `:SENSe:BANDwidth:RESolution <hz_value>` | numeric |  |
| `Video_Bandwidth` | `:SENSe:BANDwidth:VIDeo <hz_value>` | numeric |  |
| `Sweep_Time` | `:SENSe:SWEep:TIME <sweep_time_s>` | numeric |  |

### do (8)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Marker_State_OFF` | `:CALCulate:MARKer<marker_number>:STATe OFF` |  |  |
| `Marker_State_ON` | `:CALCulate:MARKer<marker_number>:STATe ON` |  |  |
| `Set_Input_Auto_Attenuation_OFF` | `:POWer:ATTenuation:AUTO OFF` |  |  |
| `Set_Input_Auto_Attenuation_ON` | `:POWer:ATTenuation:AUTO ON` |  |  |
| `Set_Power_Gain_OFF` | `:POWer:GAIN OFF` |  |  |
| `Set_Power_Gain_ON` | `:POWer:GAIN ON` |  |  |
| `Do_Update_Display` | `:SYSTem:DISPlay:UPDate` |  |  |
| `Do_Power_Cycle` | `:SYSTem:POWer:RESet` |  |  |

### rig (3)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Ref_Level_dBm` | `:DISPlay:WINDow:TRACe:Y:RLEVel <Ref_Level_dBm>;:POWer:RF:ATTenuation <Attenuation_dB>;:POWer:GAIN <Preamp_On>` | numeric |  |
| `freq_start_stop` | `:FREQuency:STARt <start_freq>;:FREQuency:STOP <stop_freq>` | numeric |  |
| `RBW_VBW_Hz` | `:SENSe:BANDwidth:RESolution <rbw_hz_value>;:SENSe:BANDwidth:VIDeo <vbw_hz_value>` | numeric |  |

### nab (8)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `all_marker_settings` | `:CALCulate:MARKer1:Y?;:CALCulate:MARKer2:Y?;:CALCulate:MARKer3:Y?;:CALCulate:MARKer4:Y?;:CALCulate:MARKer5:Y?;:CALCulate:MARKer6:Y?;:CALCulate:MARKer1:X?;:CALCulate:MARKer2:X?;:CALCulate:MARKer3:X?;:CALCulate:MARKer4:X?;:CALCulate:MARKer5:X?;:CALCulate:MARKer6:X?` |  |  |
| `Get_Reference_Level` | `:DISPlay:WINDow:TRACe:Y:RLEVel?` |  |  |
| `amplitude_settings` | `:DISPlay:WINDow:TRACe:Y:RLEVel?;:POWer:ATTenuation?;:POWer:GAIN?` |  |  |
| `Frequency_settings` | `:FREQuency:STARt?;:FREQuency:STOP?;:FREQuency:CENTer?;:FREQuency:SPAN?` |  |  |
| `Attenuation` | `:POWer:RF:ATTenuation?` |  |  |
| `bandwidth_settings` | `:SENSe:BANDwidth:RESolution?;:SENSe:BANDwidth:VIDeo?;:SENSe:BANDwidth:VIDeo:AUTO?;:INITiate:CONTinuous?;:SENSe:SWEep:TIME?` |  |  |
| `Preamp_State` | `:SENSE:POWer:RF:GAIN:STATe?` |  |  |
| `Get_error_information` | `:SYSTem:ERRor?` |  |  |
