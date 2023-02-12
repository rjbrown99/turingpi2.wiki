Here are the parts I used to assemble my Turing Pi 2 board.

* [Turing Pi 2 Motherboard](https://turingpi.com/product/turing-pi-2/)
* [Turing Pi 2 Raspberry Pi Compute Module 4 Adapter](https://turingpi.com/product/cm4-adapter), one for each CM4 you will be using
* [Turing Pi 2 IO Shield](https://turingpi.com/product/io-shield/)
* [Fractal Design Node 202 Chassis](https://www.newegg.com/black-fractal-design-node-202-mini-itx/p/N82E16811352058?Item=N82E16811352058)
* [Corsair SF600 Platinum](https://www.amazon.com/dp/B07F84FJ1G?psc=1&ref=ppx_yo2ov_dt_b_product_details)
* [Adafruit USB-to-TTL Serial Cable](https://www.amazon.com/ADAFRUIT-Industries-954-Serial-Raspberry/dp/B00DJUHGHI)
* [Raspberry Pi CM4, 8GB, 32GB CM4008032](https://www.pishop.us/product/raspberry-pi-compute-module-4-8gb-32gb-cm4008032-no-wifi/)
* [Waveshare Heatsink for Raspberry Pi](https://www.amazon.com/dp/B09NVP9C9B)
* [NVIDIA Jetson Xavier NX 16GB Module](https://www.arrow.com/en/products/900-83668-0030-000/nvidia)
* [Seeed Studio Aluminum Heatsink for Xavier NX](https://www.amazon.com/dp/B099KCW9J9)
* [Kingston Renegade NVMe SSD 1TB](https://www.kingston.com/en/ssd/gaming/kingston-fury-renegade-nvme-m2-ssd)
* [M.2 Screw Kit](https://www.amazon.com/gp/product/B07Q3DLCJ4/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
* [USB to TTL adapter for access to the BMC](https://www.amazon.com/dp/B07WX2DSVB)
* [USB A to USB A cable to flash the Raspberry Pi](https://www.amazon.com/Monoprice-Male-24AWG-Cable-Plated/dp/B002KKZRYM/)

A few notes - 

* [Turing Pi 2 Documentation](https://help.turingpi.com/hc/en-us/articles/8685707578013-Welcome)
* The docs suggest not installing a battery on the motherboard right now, there may be a bug they are working through.
* The board does not come with M.2 screws, and it takes M3 size. Link to a kit is above.
* There have been reports that imaging a Raspberry Pi CM4 module on node 1 may result in a failed write. Advice is to connect your CM4 to any node other than node 1 for the initial imaging process.