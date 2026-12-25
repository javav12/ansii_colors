
# ANSII_COLOR (nili)

ANSII color codes for nili programing language
## Use

```nili
import ansii_colors.ansii_color as color;

/*
get_ansii_colors(color,mode)

color: str (black,
        red,
        green,
        yellor,
        blue,
        purple,
        cyan,
        white)
mode:u8 (0=regular,
        1=bold,
        2=underline,
        3=background,
        4=high_intensity,
        5=bold_high_intensity,
        6=background_high_intensity)
*/
func main(){
    print(color.get_ansii_colors("red",0));
    print("Hello red world");
}
```


