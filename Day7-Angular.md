MVVM
Model
  viewModel
View

string interpolation: {{}}  inside is code.(model -> view)
property binding: [] (model -> view)
[property] = 'expression'
[value] = " ";
[src] = "imageUrl"; same as  src = "{{imageUrl}}";
Event binding (view -> model)
(event) = 'expression'

change detection cycle
1. fetching data
2. timers (setTimeout)
3. events


