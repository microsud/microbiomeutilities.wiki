# Heatmap

Many times heatmaps are used in microbiome data analysis.  The function `microbiome_heatmap` uses input as phyloseq object and employs **pheatmap** for creating pretty heatmaps.  

The example data is from [Halfvarson J et al 2017: Dynamics of the human gut microbiome in inflammatory bowel disease](https://www.nature.com/articles/nmicrobiol20174).   

```
library(microbiomeutilites)
library(viridis)

data("DynamicsIBD")

pseq <- DynamicsIBD

pseq.rare <- rarefy_even_depth(pseq, sample.size = 14000)
p <- microbiome_heatmap(pseq.rare, subset_otu = 10, 
                        VariableA = "ibd_subtype", 
                        VariableB = "diagnosis_full",
                        heatcolors = NA)
print(p)

```

[[https://github.com/microsud/microbiomeutilities/blob/master/inst/extdata/images/heatmap.png|alt=octocat]] 

The plotting options can be extended for those available in [pheatmap](https://github.com/raivokolde/pheatmap).   



