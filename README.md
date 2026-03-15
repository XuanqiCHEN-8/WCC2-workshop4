## Inspiration
Our inspiration stems from the "feedback loops" found in nature and early cybernetic theories. We were moved by the way a jellyfish pulses in the deep sea—an effortless, rhythmic expansion that sustains life. In the digital realm, machines often appear "cold" because they lack this organic tempo. We combined this biological grace with the visual language of glitch art, aiming to create a "digital pulse" that only exists when a human presence is detected. We want the viewer to feel that the machine is not just running code, but is actually alive and breathing in synchronization with them.

## Concept
This work redefines the computer from a static processing tool into a living, responsive organism. We explore the intersection of biological rhythm and algorithmic logic, where the 3D form is no longer a rigid object but a lung-like entity. By mapping hand distances to the noise parameters, we simulate a digital "breath." When we expand our hands, the machine inhales, expanding its digital volume; when we close them, it exhales, collapsing into a dense, vibrating core. This interaction suggests that in a hyper-connected era, the boundaries between human vitality and machine data are becoming increasingly blurred.

## Technical Description
We implemented a real-time data pipeline using the MediaPipe skeletal tracking system. By calculating the Euclidean distance between the thumb and index finger using a Math CHOP, we generated a dynamic control signal. This signal is processed through a Lag CHOP to ensure smooth, organic transitions, and then mapped to the Period and Amplitude of a Noise SOP. This setup modulates the vertex displacement of a high-poly sphere in real-time. Furthermore, we linked the aggregate hand distance to the Scale of a Noise COMP, creating a multi-layered distortion effect that responds to the user's physical span.

## Author
Xuanqi Chen/Lu Yao

## Reference
MediaPipe Hand Tracking in TouchDesigner: https://www.youtube.com/watch?v=e2FtkufeErY&list=PLgfxkm9xFocaQXGTxu7HlFomE05kPbO8z&index=1

TD tutorial: https://www.youtube.com/watch?v=mCdKQtlXS_0&list=PLZeDM2TloijWODqRjQrE_WwoK1inYP1PX
