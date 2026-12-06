# Lymphocytic Gastritis | Whole-Slide Pathology Teaching Case

Explore this gastric biopsy case in a virtual microscope. The whole-slide teaching images include hematoxylin and eosin (H&E) and CD3, CD8 and CD20 immunohistochemistry. You can zoom into each stain or compare the images side by side.

## Open the virtual slides

- [H&E whole-slide image](https://images.patolojiatlasi.com/lymphocytic-gastritis/HE.html)
- [CD3](https://images.patolojiatlasi.com/lymphocytic-gastritis/CD3.html), [CD8](https://images.patolojiatlasi.com/lymphocytic-gastritis/CD8.html) and [CD20](https://images.patolojiatlasi.com/lymphocytic-gastritis/CD20.html) immunohistochemistry
- [Compare stains side by side](https://images.patolojiatlasi.com/lymphocytic-gastritis/sidebyside.html)
- [Browse the gastritis chapter in Histopathology Atlas](https://www.histopathologyatlas.com/gastritis.html)

## Lenfositik gastrit | Sanal mikroskop olgusu

Mide biyopsisinin [H&E kesitini](https://images.patolojiatlasi.com/lymphocytic-gastritis/HE.html) ve [CD3](https://images.patolojiatlasi.com/lymphocytic-gastritis/CD3.html), [CD8](https://images.patolojiatlasi.com/lymphocytic-gastritis/CD8.html), [CD20](https://images.patolojiatlasi.com/lymphocytic-gastritis/CD20.html) boyamalarını inceleyin. Kesitleri [yan yana açabilir](https://images.patolojiatlasi.com/lymphocytic-gastritis/sidebyside.html) veya [Patoloji Atlası'nın gastrit bölümüne](https://www.patolojiatlasi.com/gastrit.html) geçebilirsiniz.

The HTML viewers use OpenSeadragon and Deep Zoom (.dzi) tiles. This case is for teaching and independent study.

## Atlas source excerpts

```{r language lymphocytic-gastritis, echo=FALSE, include=TRUE}

source("./R/language.R")

```




```{asis, echo = (language == "TR")}

## lenfositik gastrit {#sec-lymphocytic-gastritis}

```




```{asis, echo = (language == "EN")}

## lymphocytic gastritis {#sec-lymphocytic-gastritis}

```

```{r, eval=TRUE, include=FALSE}
if (!file.exists("./screenshots/lymphocytic-gastritisHE_screenshot.png")) {
webshot2::webshot(
  url = "https://images.patolojiatlasi.com/lymphocytic-gastritis/HE.html",
  file = "./screenshots/lymphocytic-gastritisHE_screenshot.png"
)
}


```


```{r, eval=TRUE, include=FALSE}
if (!file.exists("./screenshots/lymphocytic-gastritisCD3_screenshot.png")) {
webshot2::webshot(
  url = "https://images.patolojiatlasi.com/lymphocytic-gastritis/CD3.html",
  file = "./screenshots/lymphocytic-gastritisCD3_screenshot.png"
)
}


```


```{r, eval=TRUE, include=FALSE}
if (!file.exists("./screenshots/lymphocytic-gastritisCD8_screenshot.png")) {
webshot2::webshot(
  url = "https://images.patolojiatlasi.com/lymphocytic-gastritis/CD8.html",
  file = "./screenshots/lymphocytic-gastritisCD8_screenshot.png"
)
}


```


```{r, eval=TRUE, include=FALSE}
if (!file.exists("./screenshots/lymphocytic-gastritisCD20_screenshot.png")) {
webshot2::webshot(
  url = "https://images.patolojiatlasi.com/lymphocytic-gastritis/CD20.html",
  file = "./screenshots/lymphocytic-gastritisCD20_screenshot.png"
)
}


```


<iframe src="https://images.patolojiatlasi.com/lymphocytic-gastritis/all.html" style="height:600px;width:100%;" data-external="1"></iframe>


```{asis, echo = (language == "TR")}

### Görüntüleme Modları {-}

- [Tüm Boyamalar (Sıralı)](https://images.patolojiatlasi.com/lymphocytic-gastritis/all.html) - HE, CD3, CD8, CD20 boyamalarını sırayla inceleyin
- [Yan Yana Karşılaştırma](https://images.patolojiatlasi.com/lymphocytic-gastritis/sidebyside.html) - 2, 3 veya 4 boyamayı eş zamanlı senkronize panellerde görüntüleyin
- [Perde Karşılaştırma](https://images.patolojiatlasi.com/lymphocytic-gastritis/curtain.html) - İki boyamayı sürgülü perde ile üst üste karşılaştırın, hizalama araçları ile

```


```{asis, echo = (language == "EN")}

### Viewing Modes {-}

- [All Stains (Sequential)](https://images.patolojiatlasi.com/lymphocytic-gastritis/all.html) - Browse HE, CD3, CD8, CD20 stains in sequence
- [Side by Side Comparison](https://images.patolojiatlasi.com/lymphocytic-gastritis/sidebyside.html) - View 2, 3, or 4 stains in synchronized panels
- [Curtain Comparison](https://images.patolojiatlasi.com/lymphocytic-gastritis/curtain.html) - Overlay two stains with a draggable slider, with alignment tools

```


```{asis, echo = (language == "TR")}

**lenfositik gastrit HE**


[![Tam Ekran Görmek İçin Resmi Tıklayın](./screenshots/lymphocytic-gastritis_screenshotHE.png){width="25%"}](https://images.patolojiatlasi.com/lymphocytic-gastritis/HE.html) [Tam Ekran Görmek İçin Resmi Tıklayın](https://images.patolojiatlasi.com/lymphocytic-gastritis/HE.html)

Mikroskopik görüntüleri inceleyin:

<iframe src="https://images.patolojiatlasi.com/lymphocytic-gastritis/HE.html" style="height:600px;width:100%;" data-external="1"></iframe>

```



```{asis, echo = (language == "TR")}

**lenfositik gastrit CD3**


[![Tam Ekran Görmek İçin Resmi Tıklayın](./screenshots/lymphocytic-gastritisCD3_screenshot.png){width="25%"}](https://images.patolojiatlasi.com/lymphocytic-gastritis/CD3.html) [Tam Ekran Görmek İçin Resmi Tıklayın](https://images.patolojiatlasi.com/lymphocytic-gastritis/CD3.html)

Mikroskopik görüntüleri inceleyin:

<iframe src="https://images.patolojiatlasi.com/lymphocytic-gastritis/CD3.html" style="height:600px;width:100%;" data-external="1"></iframe>

```



```{asis, echo = (language == "TR")}

**lenfositik gastrit CD8**


[![Tam Ekran Görmek İçin Resmi Tıklayın](./screenshots/lymphocytic-gastritis_screenshotCD8.png){width="25%"}](https://images.patolojiatlasi.com/lymphocytic-gastritis/CD8.html) [Tam Ekran Görmek İçin Resmi Tıklayın](https://images.patolojiatlasi.com/lymphocytic-gastritis/CD8.html)

Mikroskopik görüntüleri inceleyin:

<iframe src="https://images.patolojiatlasi.com/lymphocytic-gastritis/CD8.html" style="height:600px;width:100%;" data-external="1"></iframe>

```


```{asis, echo = (language == "TR")}

**lenfositik gastrit CD20**


[![Tam Ekran Görmek İçin Resmi Tıklayın](./screenshots/lymphocytic-gastritisCD20_screenshot.png){width="25%"}](https://images.patolojiatlasi.com/lymphocytic-gastritis/CD20.html) [Tam Ekran Görmek İçin Resmi Tıklayın](https://images.patolojiatlasi.com/lymphocytic-gastritis/CD20.html)

Mikroskopik görüntüleri inceleyin:

<iframe src="https://images.patolojiatlasi.com/lymphocytic-gastritis/CD20.html" style="height:600px;width:100%;" data-external="1"></iframe>

```




```{comment} 
asis, echo = (language == "TR")

**lenfositik gastrit**


[![İşaretlenmiş mikroskopik görüntüleri Tam Ekran Görmek İçin Resmi Tıklayın](./screenshots/lymphocytic-gastritis_screenshot.png){width="25%"}](https://images.patolojiatlasi.com/lymphocytic-gastritis/HE_annotated.html) [İşaretlenmiş mikroskopik görüntüleri Tam Ekran Görmek İçin Resmi Tıklayın](https://images.patolojiatlasi.com/lymphocytic-gastritis/HE_annotated.html)

İşaretlenmiş mikroskopik görüntüleri inceleyin:

<iframe src="https://images.patolojiatlasi.com/lymphocytic-gastritis/HE_annotated.html" style="height:600px;width:100%;" data-external="1"></iframe>

```



```{comment}
asis, echo = (language == "TR")



<button id="tani-case-lymphocytic-gastritis-btn">Tanıyı Göster</button>
<div id="answer-lymphocytic-gastritis" style="display: none;">lenfositik gastrit</div>

<script>
  const showAnswer-lymphocytic-gastritisBtn = document.getElementById('tani-case-lymphocytic-gastritis-btn');
  const answer-lymphocytic-gastritis = document.getElementById('answer-lymphocytic-gastritis');

  showAnswer-lymphocytic-gastritisBtn.addEventListener('click', () => {
    if (answer-lymphocytic-gastritis.style.display === 'none') {
      answer-lymphocytic-gastritis.style.display = 'block';
      showAnswer-lymphocytic-gastritisBtn.textContent = 'Tanıyı Gizle';
    } else {
      answer-lymphocytic-gastritis.style.display = 'none';
      showAnswer-lymphocytic-gastritisBtn.textContent = 'Tanıyı Göster';
    }
  });
</script>



{{< video https://www.youtube.com/embed/ >}}



```



```{asis, echo = (language == "EN")}

**lymphocytic gastritis**

[![Click for Full Screen WSI](./screenshots/lymphocytic-gastritis_screenshot.png){width="25%"}](https://images.patolojiatlasi.com/lymphocytic-gastritis/HE.html) [Click for Full Screen WSI](https://images.patolojiatlasi.com/lymphocytic-gastritis/HE.html)

See Microscopy with viewer: 

<iframe src="https://images.patolojiatlasi.com/lymphocytic-gastritis/HE.html" style="height:600px;width:100%;" data-external="1"></iframe>

```


```{comment}
asis, echo = (language == "EN")

**lymphocytic gastritis**

[![Click for Full Screen Annotated WSI](./screenshots/lymphocytic-gastritis_screenshot.png){width="25%"}](https://images.patolojiatlasi.com/lymphocytic-gastritis/HE_annotated.html) [Click for Full Screen Annotated WSI](https://images.patolojiatlasi.com/lymphocytic-gastritis/HE_annotated.html)


See Annotated Microscopy with viewer: 

<iframe src="https://images.patolojiatlasi.com/lymphocytic-gastritis/HE_annotated.html" style="height:600px;width:100%;" data-external="1"></iframe>



```

```{comment}
asis, echo = (language == "EN")

<button id="dx-case-lymphocytic-gastritis-btn">Show the Diagnosis</button>
<div id="answer-lymphocytic-gastritis" style="display: none;">lymphocytic gastritis</div>

<script>
  const showAnswer-lymphocytic-gastritisBtn = document.getElementById('dx-case-lymphocytic-gastritis-btn');
  const answer-lymphocytic-gastritis = document.getElementById('answer-lymphocytic-gastritis');

  showAnswer-lymphocytic-gastritisBtn.addEventListener('click', () => {
    if (answer-lymphocytic-gastritis.style.display === 'none') {
      answer-lymphocytic-gastritis.style.display = 'block';
      showAnswer-lymphocytic-gastritisBtn.textContent = 'Hide the Diagnosis';
    } else {
      answer-lymphocytic-gastritis.style.display = 'none';
      showAnswer-lymphocytic-gastritisBtn.textContent = 'Show the Diagnosis';
    }
  });
</script>


{{< video https://www.youtube.com/embed/ >}}



```
