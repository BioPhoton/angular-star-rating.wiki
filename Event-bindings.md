# List of event bindings
- ClickEvent
- RatingChangeEvent
- HoverRatingChangeEvent

**ClickEvent**: Function (Optional)  
Callback function for star click event 
Params: $event
```html
<star-rating (starClickChange)="onClick($event)"></star-rating>
```
<img src="https://raw.githubusercontent.com/BioPhoton/angular-star-rating/master/resources/properties/prop-on_click-counter.PNG" width="290">

**RatingChangeEvent**: Function (Optional)  
Callback function for rating change event 
Params: $event
```html
<star-rating (ratingChange)="onRatingChange($event)"></star-rating>
```
<img src="https://raw.githubusercontent.com/BioPhoton/angular-star-rating/master/resources/properties/prop-on_update-2waybinding.PNG" width="290">

**HoverRatingChangeEvent**: Function (Optional)  
Callback function for hoverRating change event 
Params: $event
```html
<star-rating [hoverEnabled]="true" (hoverRatingChange)="ctrl.onHoverRatingChange($event)"></star-rating>
```
