Recipe controller -- Yaml::dump(params)


```
--- !ruby/hash-with-ivars:ActionController::Parameters
elements:
  params: !ruby/hash-with-ivars:ActionController::Parameters
    elements:
      recipe: !ruby/hash-with-ivars:ActionController::Parameters
        elements:
          servings_made: '10'
          id: '1'
          name: This is a name
          summary: MyText2
          description: MyText
          prep_times: '0'
          user_id: '1'
        ivars:
          :@permitted: false
    ivars:
      :@permitted: false
  controller: recipes
  action: update
  id: '980190962'
ivars:
  :@permitted: false
E
```