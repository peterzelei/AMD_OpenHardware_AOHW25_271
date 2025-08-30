# AMD Open Hardware project - AOHW25_271
This project develops an object detection system on the Kria KV260 board using YOLOv3. Experiments include testing the Smart Camera app for face/pedestrian detection, deploying a quantized YOLOv3 on the FPGA, evaluating performance of the DPU with C++ script, and customizing DPU architecture in Vivado to analyze inference time.

## Avnet Ultra96V2 and Kria KV260 inference benchmark

We evaluated FPGA-based inference acceleration, focusing on two boards: the Avnet Ultra96V2 and the Kria KV260. Both platforms were tested using the PYNQ framework and Vitis AI, targeting real-time object detection with YOLOv3