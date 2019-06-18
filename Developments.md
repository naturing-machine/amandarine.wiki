# ลำดับงานและการพัฒนา
## ระบบวิ่ง ᵃᵐᵃⁿᵈᵃʳⁱⁿᵉ👟ᴼⁿᴰᵃᴿᵘⁿ

(Please only use **SIMPLE** English in this section)

**ส่วนนี้จะถูกย้ายเข้าไปอยู่ในหน้า [https://github.com/naturing-machine/amandarine/projects](Projects)**

[[Development/On Da Run]] นอกจากจะเป็นส่วนเกมเพลย์หลัก ยังนับเป็นภาคแรกของเกมและเฟสแรกของงาน ตัวเกมจะไม่มีการเล่นตามเนื้อเรื่องนอกจาก Amandarine ที่จะวิ่งไปเรื่อย ๆ การบังคับใช้การแตะหน้าจอหรือกดเสปซบาร์เพื่อกระโดด กดลงเพื่อสไลด์ตัวลอดสิ่งกีดขวาง มีฟังก์ชันที่รอการพัฒนาตามลำดับคือ
1. Try out new sliding sprites. :heavy_check_mark:
1. Dust trail simulator, thinking of scaling a few circles up and down and that's it. This could be turned into a simple particle system in future for sparkling, glittering and such.  :heavy_check_mark:
1. Rewrite jumping mechanism. :heavy_check_mark:
1. Replace _ducking_ with _sliding_ based on the new jumping system. :heavy_check_mark:
1. Intro music. :heavy_check_mark:
1. Frame decoration. :heavy_check_mark: 
1. Title graphics. :heavy_check_mark:
1. Story scene. :heavy_check_mark:
1. iOS & Mobile
1. lit-html port :heavy_check_mark:
1. Ranking << Going Silver
1. การทำให้เล่นฉากเดิมซ้ำได้ อาจเปลี่ยนจากระบบวิ่งไปสุ่มไปเป็นการบันทึกฉากแบบจำกัดระยะทาง แต่อาจจะใช้วิธีเก็บ seeding number อย่างเดียวก็ได้ ต้องลองไล่โค้ดดูว่าตัว T-Rex Runner มีการใช้แฟคเตอร์เวลาที่คลาดเคลื่อนได้เข้ามากำหนดจุดวางระยะหรือไม่ แต่การบันทึกฉากแบบออกแบบเองได้ก็จำเป็นสำหรับการวิ่งหลบที่ซับซ้อนขึ้น
1. ไอเทมลอย ตรงข้ามกับสิ่งกีดขวางคือต้องคอยเก็บ เช่น เค้กส้ม :heavy_check_mark:
1. Hopping obstacles.
1. Replace red ducks' pixel-based height alteration with the new hopping system.
1. ฉาก ทำให้หลากหลายขึ้นด้วย silhouette เช่นภูเขา ต้นไม้ไกล ๆ บ้าน หรืออะไรที่แสดงเอกลักษณ์ของเส้นทางที่วิ่งอยู่
1. ปรับปรุงกราฟิกส์ให้สไตล์สอดคล้องกันมากขึ้น
1. Implement fog gradient, this can be used to replace the intro CSS animation, ie. using the gradient to limit the visible area to Amandarine while in idling state and/or darken distant obstacles during the night.
1. Rethink of audio system.

# ส่วนต่อประสานกับผู้ใช้

ใช้การควบคุมแบบสองปุ่มเป็นหลักในระบบเกมทั้งหมด ในส่วนการตั้งค่าแบบซับซ้อนหรือระบบเมนู จะใช้ปุ่มซ้ายและขวาในการหมุนวนตัวเลือก เมื่อตรงกับที่ต้องการจะใช้การกดสองปุ่มพร้อมกันเพื่อยืนยันตัวเลือก ส่วนในการเดินบนแผนที่หลัก จะใช้ปุ่มซ้ายขวาหมุนหาทิศที่จะไป ขวาตาม-ซ้ายทวนเข็มนาฬิกา แล้วกดคู่เพื่อเดินไปในทิศที่หันหน้าอยู่ น่าจะใช้การกดสองปุ่มแบบดับเบิลเพื่อหมายถึงการแคนเซิลต่าง ๆ ได้ด้วยแต่คงต้องทดสอบความเป็นธรรมชาติเพิ่มเติมก่อน

# เกมอาร์ต

## ภาพในเกม
เป็นแบบพิกเซลอาร์ต เร็ว ๆ นี้จะเปลี่ยนไปใช้เบสโมเดลสามมิติทำภาพนิ่ง เพิ่อให้สามารถรองรับฟีเจอร์การเปลี่ยนคอสตูมในอนาคต แต่จะพยายามเรนเดอร์ออกมาให้เป็นพิกเซลอาร์ตให้มากที่สุด นอกจากจะมีทีมกราฟิกส์มาช่วยทำ เพราะถ้าต้องทำทุกคอสตูมอาจจะใช้เวลามากเกินไป การใช้ต้นแบบ 3D น่าจะช่วยให้งานเสร็จง่ายขึ้น

## ภาพโปรโมทเกม
กำลังทำภาพใหญ่ขนาดวอลเปเป้อร์ 3D เรียลิสติกที่เอาสตอรี่มาเป็นคอนเซ็ปต์ เริ่มทำไปบ้างแต่คงใช้ในตัวเกมไม่ได้เพราะเรียลเกินไป

อ่าน [[การร่วมงาน|Contributions]]

# ᵃᵐᵃⁿᵈᵃʳⁱⁿᵉ👟🍊🚀ᵗʳⁱˡᵒᵍʸ
* [[ᵃᵐᵃⁿᵈᵃʳⁱⁿᵉ👟ᴼⁿᴰᵃᴿᵘⁿ|Development/On Da Run]]
* [[ᵃᵐᵃⁿᵈᵃʳ!ⁿᵉ🍊ᶠʳᵒⁿᵗ!ᵉʳ|Development/Frontier]]
* [[ᵃᵐᵃⁿᵈᵃʳiⁿᵉ🚀ᶠʳᵒⁿᵗiᵉʳ ┃ STAR CITRUS|Development/STAR CITRUS]]

