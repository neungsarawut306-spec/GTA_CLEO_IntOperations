0A8E=3,%3d% = %1d% + %2d% ; int
0A8F=3,%3d% = %1d% - %2d% ; int
0A90=3,%3d% = %1d% * %2d% ; int
0A91=3,%3d% = %1d% / %2d% ; int
0A93=0,terminate_this_custom_script
0A96=2,%2d% = actor %1d% struct
0A97=2,%2d% = car %1d% struct
0A98=2,%2d% = object %1d% struct
0A99=1,set_current_directory %1b:userdir/rootdir%
0A9A=3,%3d% = openfile %1d% mode %2d% // IF and SET
0A9B=1,closefile %1d%
0A9C=2,%2d% = file %1d% size
0A9D=3,readfile %1d% size %2d% to %3d%
0A9E=3,writefile %1d% size %2d% from %3d%
0A9F=1,%1d% = current_thread_pointer
0AA0=1,gosub_if_false %1p%
0AA1=0,return_if_false
0AA2=2,%2h% = load_library %1d% // IF and SET
0AA3=1,free_library %1h%
0AA4=3,%3d% = get_proc_address %1d% library %2d% // IF and SET
0AA9=0,is_game_version_original // always false, use 0DD6 (GET_GAME_VERSION) for Android
0AAA=2,%2d% = thread %1d% pointer // IF and SET
0AAB=1,file_exists %1d%
0AB1=-1,call_scm_func %1p%
0AB2=-1,ret
0AB3=2,var %1d% = %2d%
0AB4=2,%2d% = var %1d%
0AB7=2,get_vehicle %1d% number_of_gears_to %2d%
0AB8=2,get_vehicle %1d% current_gear_to %2d%
0ABA=1,terminate_all_custom_scripts_with_this_name %1d%
0ABD=1,vehicle %1d% siren_on
0ABE=1,vehicle %1d% engine_on
0ABF=2,set_vehicle %1d% engine_state_to %2d%
0AC6=2,get_label_pointer %1d% store_to %2d%
0AC7=2,%2d% = var %1d% offset
0AC8=2,%2d% = allocate_memory_size %1d%
0AC9=1,free_allocated_memory %1d%
0ACA=1,show_text_box %1d%
0ACB=3,show_styled_text %1d% time %2d% style %3d%
0ACC=2,show_text_lowpriority %1d% time %2d%
0ACD=2,show_text_highpriority %1d% time %2d%
0ACE=-1,show_formatted_text_box %1d%
0ACF=-1,show_formatted_styled_text %1d% time %2d% style %3d%
0AD0=-1,show_formatted_text_lowpriority %1d% time %2d%
0AD1=-1,show_formatted_text_highpriority %1d% time %2d%
0AD2=2,%2d% = player %1d% targeted_actor // IF and SET
0AD3=-1,string %1d% format %2d%
0AD4=-1,%3d% = scan_string %1d% format %2d%  // IF and SET
0AD5=3,file %1d% seek %2d% from_origin %3d% // IF and SET
0AD6=1,end_of_file %1d% reached
0AD7=3,read_string_from_file %1d% to %2d% size %3d% // IF and SET
0AD8=2,write_string_to_file %1d% from %2d% // IF and SET
0AD9=-1,write_formated_text %2d% to_file %1d%
0ADA=-1,%3d% = scan_file %1d% format %2d% // IF and SET
0ADB=2,%2d% = car_model %1o% name
0ADC=1,test_cheat %1d%
0ADD=1,spawn_car_with_model %1o% at_player_location // IF and SET // custom if-set condition
0ADE=2,%2d% = text_by_GXT_entry %1d%
0ADF=2,add_dynamic_GXT_entry %1d% text %2d%
0AE0=1,remove_dynamic_GXT_entry %1d%
0AE4=1,directory_exist %1d%
0AE5=1,create_directory %1d% // IF and SET
0AE6=3,%2d% = find_first_file %1d% get_filename_to %3d% // IF and SET
0AE7=2,%2d% = find_next_file %1d% // IF and SET
0AE8=1,find_close %1d%
0AE9=1,pop_float store_to %1d% // returns 0, ARMv7 differs from x86
0AEA=2,%2d% = actor_struct %1d% handle
0AEB=2,%2d% = car_struct %1d% handle
0AEC=2,%2d% = object_struct %1d% handle
0AEE=3,%3d% = %1d% exp %2d% // all floats
0AEF=3,%3d% = log %1d% base %2d% // all floats
0AF6=-1,ret_if_false // custom 0AB2
0AF7=-1,ret_if_true // custom 0AB2
0AF8=1,save_local_vars_named %1d% // IF and SET
0AF9=1,load_local_vars_named %1d% // IF and SET
0AFA=1,delete_local_vars_save %1d% // IF and SET
0AFB=-1,save_script_vars_named %1d% // IF and SET
0AFC=-1,load_script_vars_named %1d% // IF and SET
0AFD=1,delete_script_vars_save %1d% // IF and SET
0AFE=4,%1d% = find_custom_script_named %2d% case %3d% partial %4d% check_filename %5d% // IF and SET
0AFF=1,set_compare_flag %1d%
0CB0=1,%1d% = get_language_code
0CB1=1,%1d% = get_country_code
0CB2=2,%2d% = atof %1d%
0CB3=2,%2d% = atoi %1d%
0CB4=2,get_screen_height x %1d% y %2d%
0CB5=0,is_any_finger_onscreen // IF and SET
0CB6=3,is_finger_in_area %1d% %2d% radius %3d% // IF and SET
0CB7=4,is_finger_in_area_timed %1d% %2d% radius %3d% time_ms %4d% // IF and SET
0CB8=4,%3d% %4d% = touchxy_to_perc %1d% %2d%
0CB9=4,%3d% %4d% = spritexy_to_perc %1d% %2d%
0CBA=1,%1d% = get_max_points_num
0CBB=3,%2d% %3d% = get_pointer_xy %1d%
0CBC=4,is_finger %1d% in_area %2d% %3d% radius %4d% // IF and SET
0CBD=5,is_finger %1d% in_area_timed %2d% %3d% radius %4d% time_ms %5d% // IF and SET
0CD0=1,has_vehicle_radio %1d% // IF and SET
0CD1=1,has_vehicle_struct_radio %1d% // IF and SET
0CD2=1,%1d% = get_ram_megabytes
0CD3=1,%1d% = get_free_ram_megabytes // do not call it very often, its not fast
0CD4=2,%2d% = import_scm_addr %1d% // IF and SET
0CD5=2,export_scm_label %1d% as %2d%
0CD6=2,export_scm_value %1d% as %2d%
0CD7=2,export_scm_var %1d% as %2d%
0CD8=1,%1d% = get_last_mission_passed_time
0CD9=1,%1d% = get_last_mission_passed_name
0CDA=0,is_mission_failed // IF and SET
3A00=2,%2d% = aml_has_mod_loaded %1s% // IF and SET
3A01=3,%3d% = aml_has_mod_loaded %1s% version %2s% // IF and SET
3A02=4,aml_redirect_code %1d% add_ib %2d% to %3d% add_ib %4d%
3A03=4,aml_jump_code %1d% add_ib %2d% to %3d% add_ib %4d%
3A04=3,%3d% = aml_get_branch_dest %1d% add_ib %2d%
3A05=0,aml_mls_save
3A06=1,aml_mls_has_value %1s% // IF and SET
3A07=1,aml_mls_delete_value %1s%
3A08=2,aml_mls_set_int %1s% to %2d%
3A09=2,aml_mls_set_float %1s% to %2d%
3A0A=2,aml_mls_set_string %1s% to %2s%
3A0B=3,%3d% = aml_mls_get_int %1s% default %2d%
3A0C=3,%3d% = aml_mls_get_float %1s% default %2d%
3A0D=3,%3s% = aml_mls_get_string %1s% default %2s%
3A0E=1,do_opcode_exist %1d% // IF and SET
3A0F=2,push_string %1d% to_var %2d%
3A10=3,write_float %1d% to %2d% add_ib %3d%
3A11=1,aml_vibrate %1d% ms
3A12=0,aml_stop_vibro
3A13=2,aml_show_toast %2s% longer %1d%
3A14=1,%1d% = aml_get_battery_percentage // float
3A15=1,%1d% = aml_get_android_ver
3A16=4,aml_write_hex_at %1d% add_ib %2d% from_label %3d% size %4d%
3A17=4,aml_read_hex_at %1d% add_ib %2d% to_label %3d% size %4d%
3A18=2,aml_set_private_var %2d% = %1d%
3A19=2,%2d% = aml_get_private_var %1d%
3A1A=1,%1d% = aml_get_stack_ptr
3A1B=1,aml_push_stack %1d%
3A1C=1,%1d% = aml_pop_stack
3A1D=0,aml_only_pop_stack
3A1E=2,%2d% = aml_alloc_stack_bytes %1d%
3A1F=1,aml_dealloc_stack_bytes %1d%
3A20=2,%2d% = aml_get_aligned_value %1d%
