---
id: KB-F09EB8AF
subject: "Email notification type names in the journal: ResetPasswordEmailNotification, ConfirmationEmailNotification, OrganizationInviteNewUserEmailNotification"
plane: experiential
question: What notificationType does the journal record for reset-password, email-confirmation and member-invite emails?
questions:
  - text: Which notification type name filters reset password emails in POST /api/notifications/journal?
  - text: What is the notification type of the invite email for a new organization member?
  - text: Is it PasswordResetEmailNotification or ResetPasswordEmailNotification?
  - text: notificationType for email confirmation message
status: active
appliesTo:
  - axis: surface
    value: rest-api
anchors:
  - coordinate: POST /api/notifications/journal
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: cc1cad2a3dd117fc
    conditions: platform=3.1107.0; module:VirtoCommerce.Notifications=3.1022.0
    at: 2026-12-02T15:49:19.234Z
    by: session:0b912df1
    who: Lenajava1
---
Listed the distinct notificationType values of the last ~1000 rows of POST /api/notifications/journal on two stands. Reset password = ResetPasswordEmailNotification (no row named PasswordResetEmailNotification exists). Email confirmation = ConfirmationEmailNotification. Invites: OrganizationInviteNewUserEmailNotification (new user into an organization), OrganizationInviteExistingUserEmailNotification, CustomerInviteNewUserEmailNotification. Also seen: RegistrationEmailNotification, RegisterCompanyEmailNotification, OtpSignInEmailNotification, MfaSignInEmailNotification, OrderCreateEmailNotification, NewOrderStatusEmailNotification, CancelOrderEmailNotification, OrderPaidEmailNotification, OrderSentEmailNotification, AbandonedCartEmailNotification. Each journal row also carries `from` (the sender) unredacted, on both 3.1021.0 and 3.1022.0.
