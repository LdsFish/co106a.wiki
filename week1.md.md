終端機開啟模擬  
./HardwareSimulator.sh  
file>>load script>>執行not>>修正錯誤  
利用visual studio code修改not    
CHIP Not {
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in, b=in, out=out);
}  
再從模擬器執行一次>>success