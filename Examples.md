All the examples use the [RevAnimated model 1.22](https://civitai.com/models/7371?modelVersionId=46846) as well as gsdf/EasyNegative textual inversions ([v1](https://huggingface.co/datasets/gsdf/EasyNegative/blob/main/EasyNegative.safetensors) and [v2](https://huggingface.co/gsdf/Counterfeit-V3.0/blob/main/embedding/EasyNegativeV2.safetensors))

| preview | workflow file | description |
| ------- | ------------- | ----------- |
|  <img width=512 src="https://github.com/melMass/comfy_mtb/assets/7041726/54e33446-183f-4dda-88b3-d38a1e6de980"/>| [01-faceswap.json](https://github.com/melMass/comfy_mtb/blob/main/examples/01-faceswap.json)| Showing the basic usage of Face swap using [deepinsight/insightface](https://github.com/deepinsight/insightface) models (i.e what Roop uses), this uses this online image as reference: <p align=center><img width=150 src="https://lucasmuseum.org/assets/general/Lucas_Headshot_Color_web.jpg"/></p> |
| <img width=512 src="https://github.com/melMass/comfy_mtb/assets/7041726/c0f04a63-960c-43a7-ba78-a45cd5ac7514"/> | [02-film_interpolation.json](https://github.com/melMass/comfy_mtb/blob/main/examples/02-film_interpolation.json) | Simple example of using FILM to interpolate two inferred frames |
| <img width=512 src="https://github.com/melMass/comfy_mtb/assets/7041726/d6d66d96-fb34-40d0-9038-cbabf0714c5d"/> | [03-animation_builder-condition-lerp.json](https://github.com/melMass/comfy_mtb/blob/main/examples/03-animation_builder-condition-lerp.json)  | Using the 0-1 output of the animation builder to linearly interpolate between two prompts: `blue car` **->** `yellow car` |
| <img width=512 src="https://github.com/melMass/comfy_mtb/assets/7041726/303a1037-60d3-4b31-a589-b15d549752f6"/> |     [04-animation_builder-deforum.json](https://github.com/melMass/comfy_mtb/blob/main/examples/04-animation_builder-deforum.json)        |    *advanced* use case of the animation builder featuring a lot of the logic behind mtb nodes, this specific example will run 2 times for 30 frames stepping the seed for the second loop         |




