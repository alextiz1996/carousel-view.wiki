# carousel-view

create a new instance, need context carouselView instance and adapter

```kotlin
   val adapter = SampleAdapter()
```


```kotlin
   val carousel = Carousel(this, carousel_view, adapter)
```


set orientation: first argument set orientation and second argument set reverse layout

```kotlin 
   carousel.setOrientation(CarouselView.HORIZONTAL, false)
```  


add item: add a custom model with data


```kotlin
   carousel.add(SampleModel(1))
```

atuo scroll: first argument set enable or disable auto scrolling, second time interval scrolling, third enable or disable loop mode


```kotlin
   carousel.autoScroll(true, 5000, true)
```


scaleView: enable or disable scale center view


```kotlin
   carousel.scaleView(true)
```

addAll items: add a list of a custom model with data

```kotlin
   carousel.addAll(list)
```