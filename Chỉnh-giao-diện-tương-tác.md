Để chỉnh giao diện bạn cần vào config cho EA bằng cách click chuột phải chọn "Expert Adviser" hoặc sử dụng phím tắt F7.

Những config cần điều chỉnh:

enum e_corner{
   LEFT = CORNER_LEFT_LOWER,
   RIGHT = CORNER_RIGHT_LOWER,
};
input e_corner corner = RIGHT;
input int lengthButton = 60;
input int highButton = 30;
input int gapLength = 3;
input int fontSize = 8;
input color color1 = clrRed;
input color color2 = clrBlue;
input color color3 = clrGreen;
input color colorVolume = clrWhite;
input color colorTextButton = clrYellow;
input color colorText = clrBlue;
input color colorTextBox = clrPeachPuff;