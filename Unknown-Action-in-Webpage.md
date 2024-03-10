```

Unknown Action
The edit action could not be found for the :todo
callback on TodosController, but it is listed in the controller's
:only option.
Raising for missing callback actions is a new default in Rails 7.1, if you'd
like to turn this off you can delete the option from the environment configurations
or set `config.action_controller.raise_on_missing_callback_actions` to `false`.

```

If all APIs aren't having affiliated controller method, it fails