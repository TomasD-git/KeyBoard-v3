# KeyBoard V3
<img width="1207" height="525" alt="image" src="https://github.com/user-attachments/assets/1d313e70-1c18-4942-80a2-4d3a957fff9c" />

For reviewers: pls dont rejected if the journals arent detailed enough, i'd rather have them deflated then wait month (i want this project to be done soon)  


### 65 percent keyboard, running off of RP2040 MCU, qmk firmware.


<details>
<summary>Pictures</summary>
  
<img width="1776" height="636" alt="image" src="https://github.com/user-attachments/assets/8b67c7df-3fcd-4a34-a114-461af24f8016" />  
<img width="1551" height="511" alt="image" src="https://github.com/user-attachments/assets/59ecb317-bc7e-419d-8957-a9bbbc18ea00" />  
<img width="1426" height="561" alt="image" src="https://github.com/user-attachments/assets/aa34cb8b-80dc-472c-90fb-0d75ae8289dd" />  
<img width="1392" height="513" alt="image" src="https://github.com/user-attachments/assets/16488f99-e7c6-465d-baec-16d9e09946ed" />  
<img width="1207" height="525" alt="image" src="https://github.com/user-attachments/assets/1d313e70-1c18-4942-80a2-4d3a957fff9c" />  
<img width="1273" height="672" alt="image" src="https://github.com/user-attachments/assets/0e08e8a5-8e20-4988-b0d1-1ac9db367e1f" />  

</details>

<details>
<summary>Description</summary>
  
65 percent keyboard, uses a keyboard matrix with 66 keys which include a rotary encoder for controlling volume.    
  
The PCB stackup uses 4 layers, top and bottom for components and most of the routing, one of the 2 on the inside is a ground layer and the last one is a power layer.    

I made my own CAD enclosure with 10 screws with heatset inserts holding the frame in place.     

</details>

<details>
<summary>BOM</summary>

| Name                                | Purpose                                                                                  | Quantity | Total Cost (USD) | Link                                                  |
|-------------------------------------|------------------------------------------------------------------------------------------|----------|------------------|-------------------------------------------------------|
| M2(OD3mm) Length 2mm heatset insert | holds screws in place                                                                    | 50       | 4.33             | https://www.aliexpress.com/item/1005007469901356.html |
| M2L8 Phillips Flat Head             | screws which hold the case in place                                                      | 100      | 10.72            | https://www.aliexpress.com/item/1005012896076360.html |
| 20 x 13mm (D x H) knob cap          | cap on rotary encoder                                                                    | 2        | 4.45             | https://www.aliexpress.com/item/1005004495382658.html |
| Keycaps                             | on top of switches                                                                       | 1        | 13.99            | https://www.aliexpress.com/item/1005007360831985.html |
| 15mm Half handle rotary encoder     | on the PCB                                                                               | 2        | 4.72             | https://www.aliexpress.com/item/1005005983134515.html |
| Silent Peach V3                     | the mechanical switches used to type                                                     | 70       | 15.69            | https://www.aliexpress.com/item/1005007433195377.html |
| PCB + PCBA                          | PCB which connects all the components, plus all components and their assembly to the PCB | 2        | 136.81           | https://jlcpcb.com                                    |
| 3D printed case                     | hold pcb in place                                                                        | 1        | ???              | jlc3dp or printing legion                             |
| EU tariffs, taxes, shipping         |                                                                                          |          | 113.98           |                                                       |
|                                     |                                                                                          | Total    | 304.69           |                                                       |

</details>

<details>
<summary>Layout of the keyboard</summary>
  
<img width="900" height="278" alt="image" src="https://github.com/user-attachments/assets/7ce42de2-de3f-4dbf-9152-e1ec70efb903" />    

## Layout for https://www.keyboard-layout-editor.com/  

["Esc","1","2","3","4","5","6","7","8","9","0","-","=",{w:2},"Backspace",{w:1.5,h:1.5},"Rotary\n\n\n\n\n\nEncoder"],     
[{w:1.5},"Tab","Q","W","E","R","T","Y","U","I","O","P","[","]",{w:1.5},"/"],     
[{y:-0.25,x:15.5},"PgUp"], [{y:-0.75,w:1.75},"Caps","A","S","D","F","G","H","J","K","L",";","'",{w:2.25},"Enter"],    
[{y:-0.25,x:15.5},"PgDn"],    
[{y:-0.75,w:2.25},"Shift","Z","X","C","V","B","N","M",",",".","/",{w:1.75},"Shift",{x:0.25},"up"],    
[{w:1.25},"Ctrl",{w:1.25},"Win",{w:1.25},"Alt",{w:6.25},"Space",{w:1.25},"Alt",{w:1.25},"Fn",{x:0.75},"left","down","right"]  

</details>
