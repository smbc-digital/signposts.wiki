The front end is written in Reagent which is ReactJs in ClojureScript whre components are ClojureScript Functions

```clojure

(defn reagent-example []
    [:div.example {:id "example"}
      [:h1 "This renders as h1"]
      [:p "This is a paragraph"]])

```
This renders as 

```html
<div id="example" class="example">
    <h1>This renders as h1<h1>
    <p>This is a paragraph</p>
</div>
```


##forms

A form is create by