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

Html elements are represented as vectors e.g a paragaph 

```html
<p class="greeting" id="hello-world" title="Hello world">Hello World</p>** is reperesent as 
```

being represented as:

```clojure
[:p.greeting {:id "hello-world" :title "Hello world"} "Hello World"]
```
.
The p tag is a label the enclosed text is a string the class is represent as in css. Other attributes are in a dictionary with the attributes being a label and the values being a string