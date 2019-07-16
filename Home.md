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

sliderMode: enable or disable slider mode
```kotlin
   carousel.enableSlider(true)
```

scaleView: enable or disable scale center view

```kotlin
   carousel.scaleView(true)
```

addAll items: add a list of a custom model with data

```kotlin
   carousel.addAll(list)
```

changeListener: notify when item scrolling and changed position

```kotlin
        carousel.addCarouselListener(object : CarouselListener {
            override fun onPositionChange(position: Int) {
                Log.d(TAG, "currentPosition : $position")
            }

            override fun onScroll(dx: Int, dy: Int) {
                Log.d(TAG, "onScroll dx : $dx -- dy : $dx")
            }
        })
```


lazyload: interface for a lazyloading item when list receive at the end

```kotlin
        carousel.lazyLoad(true, object : CarouselLazyLoadListener {
            override fun onLoadMore(page: Int, totalItemsCount: Int, view: CarouselView) {
                if (hasNextPage) {
                    Log.d(TAG, "load new item on lazy mode")
                    carousel.add(SampleModel(11))
                    carousel.add(SampleModel(12))
                    carousel.add(SampleModel(13))
                    carousel.add(SampleModel(14))
                    carousel.add(SampleModel(15))
                    hasNextPage = false
                }
            }
        })
```
