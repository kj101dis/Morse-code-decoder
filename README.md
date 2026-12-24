# The Morse Code Decoder


# description
The Morse Code Decoder is a handheld device that turns taps into letters in real time. It is built around a Seeed Studio XIAO ESP32 with a 0.96 inch OLED display, and it has three buttons: SW1 for a dot, SW2 for a dash, and SW3 to clear the screen. You tap out a letter using dots and dashes, and after a short pause of about 1.2 seconds, the decoder commits that letter and shows it on the display, which can hold up to 42 characters across two lines. Under the hood, it uses a binary tree to decode each sequence, supports letters A through Z with up to four symbols, and connects the OLED over I2C at address 0x3C. The whole build costs about 44 dollars in parts, including the XIAO ESP32, the OLED display, the buttons, and the PCB.



## why i made it
I made this because I am very fond of learning Morse code. I used to know it, but I had forgotten a lot of it over time. Building this decoder was my way to practice and relearn it hands on, and having a real device to tap out dots and dashes makes learning it much more fun than just reading about it.


### pics

<img width="201" height="288" alt="Screenshot 2026-12-23 at 8 22 24 PM" src="https://github.com/user-attachments/assets/c50f4552-e601-4ca9-82f3-eb1417433d94" />

<img width="245" height="181" alt="Screenshot 2026-12-23 at 8 23 23 PM" src="https://github.com/user-attachments/assets/7ba12f49-a40f-4e3a-ae72-2daa1925161b" />

<img width="719" height="499" alt="image" src="https://github.com/user-attachments/assets/b7b5cd92-3907-4b1c-971f-84334c035699" />


##BOM

name | price |	link
|-----|-------|----------|
| seed studio mcu |	10 |	https://www.amazon.com/dp/B0B94JZ2YF |
| pcb |	4.1 |	https://cart.jlcpcb.com/shopcart/cart/
| oled |	10 |	https://amazon.com/gp/product/B0FSRQG23K
| m4 heat insert |	10 |	https://www.amazon.com/KADRICK-150PCS-Inserts-5-5mm-Insert/dp/B0FD89Y73F
| m4 button head |	10 |	https://www.amazon.com/gp/product/B0DCVVYCS8/ref=ewc_pr_img_2?smid=AU4U01987UNZX&th=1
| button |	3.5 |	https://www.lcsc.com/product-detail/C318884.html?s_z=n_q_C318884&globalKeyword=C318884
| total	71.8	|

# cad link

[onshape](https://cad.onshape.com/documents/1ea3237e61e7090dcc2f3aaa/w/9ef3d605a46f9dd758cf2261/e/5b610cd25bbbc5398fb0b3de)
