The pages component is where you can store HTML templates to serve with your phishing campaigns. redlure lets you chain up to 4 templates together in 1 campaign (through the use of buttons or your mechanism of choice).

# IMPORTANT
Templates have three requirements to function the way you want, assuming you are collecting form data:
1. The HTML `form` tag must have the `method` attribute set to `POST`
2. The HTML `form` tag must have the `action` attribute set to `{{ next_url }}`
3. `Input` fields you want to capture must have the `name` attribute set.
4. The HTML form must include a button that submits the form (i.e. `input` tag with `type="submit"`)

Example:
```
<form action="{{ next_url }}" method="POST">
    <input class="input-box" name="username">
    <input class="input-box" name="password"> 
    <input class="submit" type="submit" value="Sign In">
</form>
```

## Chaining Templates
The `{{ next_url }}` variable is used within page templates to direct visitors to the next phishing template in sequence.