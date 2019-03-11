# Bootloader
1. [STM32 ST-LINK](https://www.st.com/content/ccc/fragment/product_related/rpn_information/board_photo/group0/34/3d/b5/98/e2/6d/41/48/stm32-st-link-utility.jpg/files/stm32-st-link-utility.jpg/_jcr_content/translations/en.stm32-st-link-utility.jpg) Utility [install](https://www.st.com/en/development-tools/stsw-link004.html) & run
1. Connect & Program([generic_boot20_pc13.bin](https://github.com/rogerclarkmelbourne/STM32duino-bootloader/tree/master/binaries)) & verify by [STM32 ST Link](https://www.st.com/en/development-tools/stsw-link009.html)
    * Address : 0x08000000
    * Size : 0x5294
    * Data Width : 32 bits
1. It' can be Program upload & monitoring by USB Serial(Maple) as same as Arduino.