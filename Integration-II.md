![](https://cloud.githubusercontent.com/assets/14894725/11510347/f6ce2630-9828-11e5-81ac-0a8a955cede0.JPG)
Final Product

![](https://cloud.githubusercontent.com/assets/14894725/11461001/d701c574-96bf-11e5-8d1c-48d0241061b9.JPG)
Top View of Upper Section of Housing Before Assembly (holds speaker, video screen, and RGB receiver)

![](https://cloud.githubusercontent.com/assets/14894725/11460999/d70172cc-96bf-11e5-8bbe-871ea6487453.JPG)
Bottom View of Upper Section of Housing Before Assembly(holds the main control board)

![](https://cloud.githubusercontent.com/assets/14894725/11461000/d701b8b8-96bf-11e5-9017-8e483f05626f.JPG)
Top View of Lower Section of Housing Before Assembly(holds the power system)

![](https://cloud.githubusercontent.com/assets/14894725/11465068/1f765c1c-96fb-11e5-8b26-2792935bed62.JPG)
Top View of Assembled Upper Section of Housing (speaker, video screen, and RGB receiver shown)

![](https://cloud.githubusercontent.com/assets/14894725/11465069/1f828820-96fb-11e5-9765-6eb36575b2b7.JPG)
Breakout View of Assembled Project


[Video Demonstration](https://youtu.be/lnj6D_Dl0MI)

## Source Code

All source code for this project is open and available under the [GNU License](http://www.gnu.org/licenses/gpl.html)

Function Calls

Device Function Name Description Input Parameters 

SOMO split_checksum splits a 2-byte checksum into 2 1-byte values &low, &high, input 

SOMO get_checksum generates a 2-byte checksum cmd, feedback, para1, para2 

SOMO next plays next track   

SOMO previous plays the previous track   

SOMO volume_inc increases the volume by 1   

SOMO volume_dec decreases the volume by 1   

SOMO max_volume sets the volume to 30 (Max)   

SOMO sleep puts the SOMO-II into a sleep state   

SOMO reset resets the SOMO-II   

SOMO play plays the audio track selected (if selected) 

SOMO pause pause the current playing track   

SOMO stop stop the current playing track   

SOMO query_volume query the current volume   

SOMO query_tracks_sd query the number of files present on the SD 

SOMO query_current_track_sd query the current playing track on the SD 

SOMO query_tracks_folder query the number of tracks in the folder folder_number 

SOMO play_bomb convenience function to play bomb 

SOMO play_heal convenience function to play heal explosion   

SOMO play_nuke convenience function to play nuke explosion   

SOMO play_stun convenience function to play stun explosion   

SOMO play_track plays track with given input parameters folder_number, track_number 

SOMO set_volume sets volume with given input parameters volume 

LED begin establishes I2C communications i2c_address (0x70 default) 

LED set_brightness sets LED brightness (Max at 15) brightness 

LED blink_rate sets LED blink rate blink rate 

LED write_display sends the display buffer to the LED device   

LED clear clears the display buffer   

LED draw_pixel writes a pixel at the x-y coordinates to the 

Main Code

 #include "GlobalVars.h"

 #include "system.h"

 #include "CONU2.h"

 #include "PLIBI2C2.h"

 #include "LightSensor.h"

 #include "led.h"

 #include "timer.h"

 #include "audio.h"

int main ( void )

{ 

PPSInput(2, U2RX, RPB11);          //Assign U2RX to pin RPB11

PPSOutput(4,RPB10, U2TX);          //Assign U2TX to pin RPB10

 ANSELA =0; //make sure analog is cleared

 ANSELB =0;

 initU2();

 InitI2C_Master();

 ir_init();

 ir_disable(); // turn off interupt

 Explode_Now=0;

     led_begin(0x70);

     clear();

     write_display();

        play_track(0x04,0x01);

            Delay100ms(10);

            set_volume(0x1E);//turn up to 1E on battery and 19 on pickit3

            Delay100ms(10);

            play_track(0x04,0x02); 

            while(MODE==0)

            {

            MODE =check_light(); // returns 0 for default 1 for yellow/stun, 2 for red/damage, 3 for 

green/nuke, 4 for blue/heal

            The_bomb(MODE);

            }

            clock_countdown(MODE);

            

            Exit_Delay100ms(timevar); //delay 100ms_stun            

            Explode(MODE); //

            Delay100ms(10); // delay 1s (so explode image lasts

            clock_cooldown(MODE);

            play_track(0x04,0x02);

            MODE=0;

            clear();

        

        } 

}

int The_bomb(int mode)

{

    clear();

                if (MODE==0)

            {

            draw_pixel(4,4,RED);

            draw_pixel(3,3,GREEN);

            draw_pixel(3,4,YELLOW);

            draw_pixel(4,3,YELLOW);

            write_display();

            timevar=0;

            return;

            }

            timevar=0;

            ir_enable();

                if (mode==1) //Stun

            {

            play_track(0x03,0x04);

            return;

            }

            if (mode==2) //Bomb

            {               

            play_track(0x03,0x01);

            return;

            }

            if (mode==3) //Nuke

            {

            play_track(0x03,0x03);

            return;

            }

            if (mode==4) //Heal

            {

            play_track(0x02,0x02);

            return;

            }

}

void Explode(int mode)

{

ir_disable();

Explode_Now=0;

clear();

            if (mode==1) //Stun

            {

            play_stun();

            draw_stun(YELLOW);

            write_display();

            ir_stun();

            return;

            }

            if (mode==2) //Bomb

            {

            play_bomb();

            draw_bomb(RED);

            write_display();

            ir_damage();

            return;

            }

            if (mode==3) //Nuke

            {

            play_nuke();

            draw_nuke(GREEN);

            write_display();

            ir_nuke();

            return;

            }

            if (mode==4) //Heal

            {

            play_track(0x03,0x02);

            draw_heal(RED);

            write_display();

            ir_health();

            return;

            }

    timevar=0;

}

void clock_countdown(int mode) //10seconds unless break condition set

{

    int fill;

    int outline;

    if(mode==1){fill=YELLOW;outline=YELLOW;}

    if(mode==2){fill=RED;outline=YELLOW;}

    if(mode==3){fill=GREEN;outline=YELLOW;}

    if(mode==4){fill=GREEN;outline=GREEN;}

            draw_circle(fill);

            write_display();

            Exit_Delay100ms(7);

            clear();

            one_oclock(outline,fill);

            write_display();

            Exit_Delay100ms(8);

            clear();

            two_oclock(outline,fill);

            write_display();

            Exit_Delay100ms(7);

            clear();

            three_oclock(outline,fill);

            write_display();

            Exit_Delay100ms(7);

            clear();

            four_oclock(outline,fill);

            write_display();

            Exit_Delay100ms(7);

            clear();

            five_oclock(outline,fill);

            write_display();

            Exit_Delay100ms(7);

            clear();

            six_oclock(outline,fill);

            write_display();

            Exit_Delay100ms(7);

            clear();

            seven_oclock(outline,fill);

            write_display();

            Exit_Delay100ms(7);

            clear();

            eight_oclock(outline,fill);

            write_display();

            Exit_Delay100ms(7);

            clear();

            nine_oclock(outline,fill);

            write_display();

            Exit_Delay100ms(7);

            clear();

            ten_oclock(outline,fill);

            write_display();

            Exit_Delay100ms(7);

            clear();

            eleven_oclock(outline,fill);

            write_display();

            Exit_Delay100ms(7);

            clear();

            twelve_oclock(outline,fill);

            write_display();

            Exit_Delay100ms(8);

            clear();

            draw_filled_circle(fill);

            write_display();

            Exit_Delay100ms(7);

            clear();

}

void clock_cooldown(int mode) //1 minute

{

    int fill;

    int outline;

    clear();

    write_display();

    play_track(0x04,0x04);

    if(mode==1){fill=YELLOW;outline=YELLOW;}

    if(mode==2){fill=RED;outline=YELLOW;}

    if(mode==3){fill=GREEN;outline=YELLOW;}

    if(mode==4){fill=GREEN;outline=GREEN;}

            draw_filled_circle(fill);

            write_display();

            Delay100ms(42);

            clear();

            twelve_oclock(outline,fill);

            write_display();

            Delay100ms(42);

            clear();

            eleven_oclock(outline,fill);

            write_display();

            Delay100ms(42);

            clear();

            ten_oclock(outline,fill);

            write_display();

            Delay100ms(42);

            clear();

            nine_oclock(outline,fill);

            write_display();

            Delay100ms(42);

            clear();

            eight_oclock(outline,fill);

            write_display();

            Delay100ms(42);

            clear();

            seven_oclock(outline,fill);

            write_display();

            Delay100ms(42);

            clear();

            six_oclock(outline,fill);

            write_display();

            Delay100ms(42);

            clear();

            five_oclock(outline,fill);

            write_display();

            Delay100ms(42);

            clear();

            four_oclock(outline,fill);

            write_display();

            Delay100ms(42);

            clear();

            three_oclock(outline,fill);

            write_display();

            Delay100ms(42);

            clear();

            two_oclock(outline,fill);

            write_display();

            Delay100ms(42);

            clear();

            one_oclock(outline,fill);

            write_display();

            Delay100ms(43);

            clear();

            draw_circle(fill);

            write_display();

            Delay100ms(43);

            clear();

}