# IAMYOU
HEMMITTAI: The Darkside Oracle
hemmittai/
├─ frontend/               <-- React Dashboard
│   ├─ package.json
│   ├─ public/
│   └─ src/
│       └─ CommunityDashboard.jsx
├─ api/                    <-- Serverless functions (Stripe)
│   ├─ create-checkout-session.js
│   └─ webhook.js          <-- optional for verifying payments
└─ package.json
import Stripe from "stripe";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

export default async function handler(req, res) {
  const { priceId } = req.body;
  try {
    const session = await stripe.checkout.sessions.create({
      payment_method_types: ["card"],
      mode: "subscription",
      line_items: [{ price: priceId, quantity: 1 }],
      success_url: "https://your-vercel-site.vercel.app/dashboard?session=success",
      cancel_url: "https://your-vercel-site.vercel.app/dashboard?session=cancel",
    });
    res.status(200).json({ url: session.url });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
}
const startSubscription = async (plan) => {
  const priceId = plan === 'monthly' ? 'price_XXXX_monthly' : 'price_XXXX_yearly'; // replace with your Stripe Price IDs

  const res = await fetch("/api/create-checkout-session", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ priceId }),
  });

  const data = await res.json();
  window.location.href = data.url;
};
<div className="flex gap-3 justify-center mt-4">
  <button onClick={() => startSubscription('monthly')} className="px-4 py-2 rounded-2xl bg-gradient-to-r from-[#6d28d9] to-[#ec4899]">
    $25 / month
  </button>
  <button onClick={() => startSubscription('yearly')} className="px-4 py-2 rounded-2xl bg-gradient-to-r from-[#6d28d9] to-[#ec4899]">
    $99 / year
  </button>
</div>
import Stripe from "stripe";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

export default async function handler(req, res) {
  const sig = req.headers["stripe-signature"];
  let event;

  try {
    event = stripe.webhooks.constructEvent(req.body, sig, process.env.STRIPE_WEBHOOK_SECRET);
  } catch (err) {
    return res.status(400).send(`Webhook Error: ${err.message}`);
  }

  if (event.type === "checkout.session.completed") {
    const session = event.data.object;
    console.log("Payment succeeded for:", session.customer_email);
    // Here you can update your database to mark the user as a member
  }

  res.json({ received: true });
}
