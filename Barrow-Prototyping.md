Device	Function Name	Description	Input Parameters	Return Value
SOMO	split_checksum	splits a 2-byte checksum into 2 1-byte values	&low, &high, input	low by reference, high by reference
SOMO	get_checksum	generates a 2-byte checksum	cmd, feedback, para1, para2	2-byte checksum
SOMO	next	plays next track	 	
SOMO	previous	plays the previous track	 	
SOMO	volume_inc	increases the volume by 1	 	
SOMO	volume_dec	decreases the volume by 1	 	
SOMO	max_volume	sets the volume to 30 (Max)	 	
SOMO	sleep	puts the SOMO-II into a sleep state	 	
SOMO	reset	resets the SOMO-II	 	
SOMO	play	plays the audio track selected (if selected) else the first track on the SD card	 	
SOMO	pause	pause the current playing track	 	
SOMO	stop	stop the current playing track	 	
SOMO	query_volume	query the current volume	 	volume
SOMO	query_tracks_sd	query the number of files present on the SD card	 	number of files
SOMO	query_current_track_sd	query the current playing track on the SD card	 	current track
SOMO	query_tracks_folder	query the number of tracks in the folder	folder_number	number of tracks in the folder
SOMO	play_bomb	convenience function to play bomb explosion	 	
SOMO	play_heal	convenience function to play heal explosion	 	
SOMO	play_nuke	convenience function to play nuke explosion	 	
SOMO	play_stun	convenience function to play stun explosion	 	
SOMO	play_track	plays track with given input parameters	folder_number, track_number	
SOMO	set_volume	sets volume with given input parameters	volume	
LED	begin	establishes I2C communications	i2c_address (0x70 default)	
LED	set_brightness	sets LED brightness (Max at 15)	brightness	
LED	blink_rate	sets LED blink rate	blink rate	
LED	write_display	sends the display buffer to the LED device	 	
LED	clear	clears the display buffer	 	
LED	draw_pixel	writes a pixel at the x-y coordinates to the display buffer	x, y, color	