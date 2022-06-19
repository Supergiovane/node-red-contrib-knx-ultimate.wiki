# 案例

假设您从 **函数节点** 向设置了组地址和数据类型的 knx-ultimate 节点发送消息。<br/><br/>

## 概述
要对完全支持 RGBW 的颜色为灯调色，需要传递红色、绿色、蓝色和白色中的颜色数据值，包括每个值的有效性位。<br/>
创建一个函数节点并且将下面的内容粘贴到节点里。<br/>

**设置 RGBW, DPT 251.600**

```javascript

// 每一种颜色的数据范围都是0-255, the latest 4 bits in range 0 to 1
// red:0-255, green:0-255, blue:0-255, white:0-255, mR:0-1, mG:0-1, mB:0-1, mW:0-1
msg.payload={red:90, green:200, blue:30, white:120, mR:1, mG:1, mB:1, mW:1};
return msg;

```
