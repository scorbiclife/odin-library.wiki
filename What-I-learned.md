## What I learned while developing this

- Returning variables inside modules can break.
    - As an example, see this:
        ```js
        function makeModule() {
            let field = 0;
            function updateField() {
                field = field + 1;
            }
            return {
                field,
                updateField,
            }
        }
        const module = makeModule();
        module.field; // 0
        module.updateField();
        module.field; // 0
        ```
        - Accesses to `module.field` after `module.updateField()` returns the old value, because when `makeModule` returns the variable `module.field` is bound to the **value** of the variable `field` at that moment.
        - Possible Solutions:
            ```js
            function makeModule() {
                const module = {
                    field: 0;
                };
                function updateField() {
                    module.field = module.field + 1;
                }
                return module;
            }
            const module = makeModule();
            module.field; // 0
            module.updateField();
            module.field; // 1
            ```
            ```js
            function makeModule() {
                let field = 0;
                function getField() {
                    return field;
                }
                function updateField() {
                    field = field + 1;
                }
                return {
                    getField,
                    updateField,
                };
            }
            const module = makeModule();
            module.getField(); // 0
            module.updateField();
            module.getField(); // 1
            ```
            - I chose the latter solution because I wanted to make a system that avoids this kind of errors completely.