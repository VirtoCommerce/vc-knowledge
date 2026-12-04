---
id: KB-AC0A064C
subject: "Before the VCST-7165 fix, a requestRegistration answer containing InvalidEmail showed no error at all on /sign-up; the vue-i18n compile error reached App Insights as \"SyntaxError: 10\", not the browser console"
plane: experiential
question: What did /sign-up show, and what was logged, when requestRegistration returned InvalidEmail on a theme with the raw @ in identity_error.InvalidEmail?
questions:
  - text: Why does sign-up show nothing after a server InvalidEmail error?
  - text: Where does a vue-i18n message compilation error show up in a production storefront build?
  - text: "What does SyntaxError: 10 in App Insights from the storefront mean?"
status: active
appliesTo:
  - axis: actor
    value: guest
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /sign-up
  - coordinate: Mutation.requestRegistration
evidence:
  - method: observation
    deployment: vcst_qa
    build: 6d9ac9f277a952c8
    conditions: theme=2.64.0-pr-2692-0ff0-0ff0bd28; account_type=Personal; server_answer=mocked
    defect: VCST-7165
    at: 2026-12-04T12:50:45.771Z
    by: session:7e2bce85
    who: ivan-kalachikov
    note: "distinct: The other entry says where the errors render on a fixed build; this one is the pre-fix defect (nothing renders) and where its exception is logged."
---
Guest, Chromium, theme 2.64.0-pr-2692-0ff0-0ff0bd28 (built before vc-frontend PR #2725). The requestRegistration answer was fulfilled locally with succeeded=false and errors [InvalidEmail, PasswordTooShort]. After Sign up: no field turned invalid, no message under Email or Password, no alert; the button went back to idle and the page stayed on /sign-up. The browser console logged nothing (0 errors, 0 warnings). The exception went to Application Insights only (POST /v2/track ExceptionData typeName SyntaxError, message "SyntaxError: 10", stack in the vue-i18n bundle's message parser, properties.info https://vuejs.org/error-reference/#runtime-5, i.e. a component event handler). 10 is @intlify/message-compiler CompileErrorCodes.INVALID_LINKED_FORMAT: the raw @ in "johndoe@gmail.com" starts a linked message. Because t() throws inside the errors forEach, PasswordTooShort after it was dropped too. Fixed on theme 2.64.0-alpha.2716, which escapes it as {'@'}. Look for the error in App Insights, not the console.
