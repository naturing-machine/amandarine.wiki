# ลำดับงานและการพัฒนา
## ระบบวิ่ง ᵃᵐᵃⁿᵈᵃʳⁱⁿᵉ👟ᴼⁿᴰᵃᴿᵘⁿ

(Please only use **SIMPLE** English in this section)

ส่วนนี้จะเป็นส่วนเกมเพลย์หลัก นับเป็นภาคแรกของเกมและเฟสแรกของงาน ตัวเกมจะไม่มีการเล่นตามเนื้อเรื่องนอกจาก Amandarine วิ่งไปเรื่อย ๆ การบังคับใช้การแตะหน้าจอหรือกดเสปซบาร์เพื่อกระโดด กดลงเพื่อสไลด์ตัวลอดสิ่งกีดขวาง การสไลด์ตัวยังไม่แน่ใจว่าในแบบโมบายล์จะใช้การควบคุมอย่างไร มีฟังก์ชันที่รอการพัฒนาตามลำดับคือ
1. Try out new sliding sprites. :heavy_check_mark:
1. Dust trail simulator, thinking of scaling a few circles up and down and that's it. This could be turned into a simple particle system in future for sparkling, glittering and such.  :heavy_check_mark:
1. Rewrite jumping mechanism. :heavy_check_mark:
1. Replace _ducking_ with _sliding_ based on the new jumping system. :heavy_check_mark:
1. Intro music. :white_check_mark:
1. Frame decoration.
1. Title graphics.
1. Story scene.
1. iOS & Mobile
1. WebComponents port
1. Ranking << Going Silver
1. การทำให้เล่นฉากเดิมซ้ำได้ อาจเปลี่ยนจากระบบวิ่งไปสุ่มไปเป็นการบันทึกฉากแบบจำกัดระยะทาง แต่อาจจะใช้วิธีเก็บ seeding number อย่างเดียวก็ได้ ต้องลองไล่โค้ดดูว่าตัว T-Rex Runner มีการใช้แฟคเตอร์เวลาที่คลาดเคลื่อนได้เข้ามากำหนดจุดวางระยะหรือไม่ แต่การบันทึกฉากแบบออกแบบเองได้ก็จำเป็นสำหรับการวิ่งหลบที่ซับซ้อนขึ้น
1. ไอเทมลอย ตรงข้ามกับสิ่งกีดขวางคือต้องคอยเก็บ เช่น เค้กส้ม
1. Hopping obstacles.
1. Replace red ducks' pixel-based height alteration with the new hopping system.
1. ฉาก ทำให้หลากหลายขึ้นด้วย silhouette เช่นภูเขา ต้นไม้ไกล ๆ บ้าน หรืออะไรที่แสดงเอกลักษณ์ของเส้นทางที่วิ่งอยู่
1. ปรับปรุงกราฟิกส์ให้สไตล์สอดคล้องกันมากขึ้น
1. Implement fog gradient, this can be used to replace the intro CSS animation, ie. using the gradient to limit the visible area to Amandarine while in idling state and/or darken distant obstacles during the night.
1. Rethink of audio system.

## Web Component
เปลี่ยนให้เกมอยู่ในรูปของ Web Component เพื่อพัฒนาต่อได้ง่าย จะใช้ Polymer ในการพัฒนาทั้งหมด

## ระบบ Ranking
การเชื่อมต่อกับโพรไฟล์ของผู้ใช้ ทวิตเตอร์ และ เฟซบุ๊ก โดยในส่วนนี้จะใช้ระบบผู้ใช้ของ Firebase

## เนื้อเรื่องและเกมแบบออนไลน์
ออกแบบระบบเกมเพื่อเล่นแบบเนื้อเรื่อง เช่นให้มีการเดินทางระหว่างเมือง ซื้อที่ดินปลูกส้ม ทำร้านขายเค้กส้ม ~~เปิดร้านข้าวแกงพะแนงไก่~~ เก็บเงิน

# เกมอาร์ต

## ภาพในเกม
เป็นแบบพิกเซลอาร์ต เร็ว ๆ นี้จะเปลี่ยนไปใช้เบสโมเดลสามมิติทำภาพนิ่ง เพิ่อให้สามารถรองรับฟีเจอร์การเปลี่ยนคอสตูมในอนาคต แต่จะพยายามเรนเดอร์ออกมาให้เป็นพิกเซลอาร์ตให้มากที่สุด นอกจากจะมีทีมกราฟิกส์มาช่วยทำ เพราะถ้าต้องทำทุกคอสตูมอาจจะใช้เวลามากเกินไป การใช้ต้นแบบ 3D น่าจะช่วยให้งานเสร็จง่ายขึ้น

## ภาพโปรโมทเกม
กำลังทำภาพใหญ่ขนาดวอลเปเป้อร์ 3D เรียลิสติกที่เอาสตอรี่มาเป็นคอนเซ็ปต์ เริ่มทำไปบ้างแต่คงใช้ในตัวเกมไม่ได้เพราะเรียลเกินไป

อ่าน [[การร่วมงาน|Contributions]]

# ᵃᵐᵃⁿᵈᵃʳⁱⁿᵉ👟🍊🚀ᵗʳⁱˡᵒᵍʸ

อ่าน [[แผนงานภาคจบ ᵃᵐᵃⁿᵈᵃʳiⁿᵉ🚀ᶠʳᵒⁿᵗiᵉʳ ┃ STAR CITRUS|STAR CITRUS]]

