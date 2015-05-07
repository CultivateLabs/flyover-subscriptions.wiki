Welcome to the flyover-subscriptions wiki!


## Stripe Events
flyover_subscriptions includes the [stripe_events](https://github.com/integrallis/stripe_event) gem to handle webhooks. The engine mounts stripe_events at `/stripe/events`, so if you set your webhooks to post to that URL (relative to where you mounted flyover_subscriptions), you can then subscribe to those webhooks in your initializer:

### Initializer

```
FlyoverSubscriptions.configure do |config|
  config.current_subscriber_method = "current_user"
  config.notifications_from_email = "subscriptions@hooraylearning.com"
  config.notifications_admin_email = "subscriptions@hooraylearning.com"
end

Stripe.api_key = ENV['STRIPE_SECRET']
StripeEvent.configure do |events|
  events.subscribe 'invoice.payment_failed' do |event|
    # Define subscriber behavior based on the event object
    # event.data.object #=> #<Stripe::Charge:0x3fcb34c115f8>
    # event.data.object.failure_code (card_declined)
    # event.data.object.failure_message (Your card was declined)
    # event.data.object.customer (stripe customer token)
    subscription = FlyoverSubscriptions::Subscription.find_by(stripe_customer_token: event.data.object.customer)
    FlyoverSubscriptions::StripeEventsMailer.invoice_payment_failed_notify_customer(subscription.subscriber, "Hooray Writing", "The Hooray Learning Team", "Greetings").deliver if subscription.present?
    FlyoverSubscriptions::StripeEventsMailer.invoice_payment_failed_notify_admin(subscription.subscriber, "Hooray Writing", event.data.object.id).deliver if subscription.present?
  end

  events.subscribe 'customer.subscription.deleted' do |event|
    subscription = FlyoverSubscriptions::Subscription.find_by(stripe_customer_token: event.data.object.customer)
    if subscription.present?
      subscription.update_column("archived_at", Time.now)
      FlyoverSubscriptions::StripeEventsMailer.subscription_deleted_notify_customer(subscription.subscriber, "Hooray Writing", "The Hooray Learning Team", "Greetings").deliver
      FlyoverSubscriptions::StripeEventsMailer.subscription_deleted_notify_admin(subscription.subscriber, "Hooray Writing", event.data.object.id).deliver
    end
  end
end
```

### en.yml Subject Lines
Set the email subject lines in your translation file:

```
en:
  flyover_subscriptions:
    stripe_events_mailer:
      invoice_payment_failed_notify_customer:
        subject: "[Stripe] Failed Credit Card Payment"
      invoice_payment_failed_notify_admin:
        subject: "[Stripe] Failed Credit Card Payment"
      subscription_deleted_notify_customer:
        subject: "[Stripe] Subscription Deleted"
      subscription_deleted_notify_admin:
        subject: "[Stripe] Subscription Deleted"
```