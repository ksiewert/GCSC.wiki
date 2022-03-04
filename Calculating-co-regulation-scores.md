### Note: this page is a work-in-progress. Additional explanation to come.


## 1. **Compute gene models**
 Instructions for how to do this are available under "Computing your own functional weights" on the [FUSION webpage](http://gusevlab.org/projects/fusion/).

## 2. **Impute expression into reference panel**
Impute expression into reference panel individuals using gene expression models from step 1. This can be done easily using plink:
```
plink --bfile inputBedFile --score inputGeneModel 1 2 4 center --out outputFile
```

## 3. **Compute squared correlations between genes**
This can be done in python by putting all imputed expression values into a numpy array (with rows as genes and columns as individuals) and running:
```
 np.corrcoef(expMatrix)**2
```

## 4. **Set correlation values at genes >2MB from each other to zero.**
 This is to reduce noise in the co-regulation score estimate. Some sample code to do this is:
```
def getAllGenesNearEachOther(dist,allGenes,tissue):
    pos = np.loadtxt("genes.pos",skiprows=1,dtype=str)
    pos[:,1] = [pos[i,1].split("/")[1].replace(tissue+".","").replace(".wgt.RDat","") for i in range(pos.shape[0])]
    geneChroms = dict(pos[:,[1,3]]) 
    geneStarts = dict(pos[:,[1,4]])
    geneEnds = dict(pos[:,[1,5]])
    c = np.zeros((len(allGenes),len(allGenes)))
    for i in range(0,len(allGenes)):
        iName = allGenes[i].replace(tissue+".","")
        ch = geneChroms[iName]
        for j in range(i,len(allGenes)):
            nearby=False 
            jName = allGenes[j].replace(tissue+".","")
            if ch==geneChroms[jName] and geneNearEachOther(int(geneStarts[iName]),int(geneEnds[iName]),int(geneStarts[jName]),int(geneEnds[jName]),dist):
                nearby =True
            c[i,j] = nearby
            c[j,i] = nearby
            
    corr2[np.where(c==False)] = 0
```

## 5. **Apply bias correction to diagonal elements**
```
d = np.diag_indices_from(corr2)
ratio = np.minimum(np.maximum(0,np.array(r2s)[indices2]),np.array(hsqs)[indices2])/np.array(hsqs)[indices2]
meanratio=np.mean(ratio)
corr2[d]= np.maximum(ratio,meanratio)
```
