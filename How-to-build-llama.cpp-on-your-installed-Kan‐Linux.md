llama.cpp is our featured, customized local AI inference engine in Kan-Linux. Here are the steps to build llama.cpp on your installed Kan-Linux.

Project [ggml-hexagon](https://github.com/kan-linux/ggml-hexagon) is our fully open-source & customized llama.cpp. It adds some features that upstream llama.cpp does not support.

```
git clone https://github.com/kan-linux/ggml-hexagon

cd ggml-hexagon

./scripts/build-run-ggmlvulkan-x86-linux.sh (will download Vulkan SDK automatically)

source prebuilts/Vulkan_SDK/1.4.304.1/setup-env.sh

vulkaninfo

vulkanCapsViewer

./scripts/build-run-ggmlvulkan-x86-linux.sh build

./scripts/build-run-ggmlvulkan-x86-linux.sh run_llamacli qwen3-2b

```

<img width="1920" height="1080" alt="screenshot-2026-10-31_12-43-57-111" src="https://github.com/user-attachments/assets/748ac862-644d-4fa1-befa-d91d4bcf50ef" />
<img width="1920" height="1080" alt="screenshot-2026-10-31_12-46-28-622" src="https://github.com/user-attachments/assets/0aefe91b-1fa2-443f-b104-ee39eb1cb6ea" />
<img width="1920" height="1080" alt="screenshot-2026-10-31_12-46-52-294" src="https://github.com/user-attachments/assets/7587b3f5-8fd4-4395-8ddc-27bbe53b492f" />
<img width="1920" height="1080" alt="screenshot-2026-10-31_12-48-55-924" src="https://github.com/user-attachments/assets/669b7e50-347c-4a90-9b5a-812c4148e48a" />


<img width="1920" height="1080" alt="screenshot-2026-11-01_11-01-47-541" src="https://github.com/user-attachments/assets/dcd03ad0-59cf-4c12-8f9c-25c61880ee2d" />
