Welcome to the fox-g20-gpio-driver wiki! the gpio-driver is provided to easy use with fox g20 internal server
to set the program you have to see the pinout and set it in main program pinout link: https://www.acmesystems.it/pinout_foxg20 

***
`int main() { S_GPIO_LINE LED; // (declaration d’une structure LED) LED.id_pin=11; // (set id )
 sprintf(LED.id_line, "A11"); //(set IC Pin) load_gpio_line(&LED); // ( Activation de la ligne) set_gpio_direction(&LED, OUT); //(set input or output ) while(1){ set_gpio_line(&LED, 1); //(Allumer) sleep(1); set_gpio_line(&LED, 0); //( Etteindre) sleep(1); } return 0 ;}`