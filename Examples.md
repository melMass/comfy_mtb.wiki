All the examples use the [RevAnimated model 1.22](https://civitai.com/models/7371?modelVersionId=46846) as well as gsdf/EasyNegative textual inversions ([v1](https://huggingface.co/datasets/gsdf/EasyNegative/blob/main/EasyNegative.safetensors) and [v2](https://huggingface.co/gsdf/Counterfeit-V3.0/blob/main/embedding/EasyNegativeV2.safetensors))

| preview | workflow file | description |
| ------- | ------------- | ----------- |
|  <img width=512 src="https://github.com/melMass/comfy_mtb/assets/7041726/6c832349-d10b-4a22-b58f-d5d09fbe29e7"/>| [01-faceswap.json](https://github.com/melMass/comfy_mtb/blob/main/examples/01-faceswap.json)| Showing the basic usage of Face swap using [deepinsight/insightface](https://github.com/deepinsight/insightface) models (i.e what Roop uses), this uses this online image as reference: <p align=center><img width=150 src="https://lucasmuseum.org/assets/general/Lucas_Headshot_Color_web.jpg"/></p> |
| <img width=512 src="https://github.com/melMass/comfy_mtb/assets/7041726/26657510-595e-4c82-a61a-64796f3ac283"/> | [02-film_interpolation.json](https://github.com/melMass/comfy_mtb/blob/main/examples/02-film_interpolation.json) | Simple example of using FILM to interpolate two inferred frames |
| <img width=512 src="https://github.com/melMass/comfy_mtb/assets/7041726/c15644ba-2435-4ed4-afa9-e7620f3cf41c"/> | [03-animation_builder-condition-lerp.json](https://github.com/melMass/comfy_mtb/blob/main/examples/03-animation_builder-condition-lerp.json)  | Using the 0-1 output of the animation builder to linearly interpolate between two prompts: `blue car` **->** `yellow car` |
| <img width=512 src="https://github.com/melMass/comfy_mtb/assets/7041726/a6513aff-0b5d-493d-b34f-cc54c811b69e"/>|     [04-animation_builder-deforum.json](https://github.com/melMass/comfy_mtb/blob/main/examples/04-animation_builder-deforum.json)        |    *advanced* use case of the animation builder featuring a lot of the logic behind mtb nodes         |


