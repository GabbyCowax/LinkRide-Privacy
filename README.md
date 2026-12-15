<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Privacy Policy - LinkRide</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      line-height: 1.65;
      color: #1f2937;
      max-width: 820px;
      margin: 0 auto;
      padding: 28px 20px;
      background-color: #ffffff;
    }
    h1 {
      font-size: 1.9rem;
      color: #111827;
      border-bottom: 2px solid #e5e7eb;
      padding-bottom: 10px;
    }
    h2 {
      font-size: 1.3rem;
      color: #111827;
      margin-top: 28px;
    }
    h3 {
      font-size: 1.05rem;
      color: #374151;
      margin-top: 18px;
    }
    ul {
      padding-left: 22px;
    }
    li {
      margin-bottom: 8px;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin: 16px 0;
      font-size: 0.95rem;
    }
    th, td {
      border: 1px solid #d1d5db;
      padding: 10px 12px;
      text-align: left;
      vertical-align: top;
    }
    th {
      background-color: #f3f4f6;
      font-weight: 600;
    }
    .meta-box {
      background-color: #f9fafb;
      border: 1px solid #e5e7eb;
      border-radius: 6px;
      padding: 14px 16px;
      margin-bottom: 24px;
    }
    a {
      color: #2563eb;
      text-decoration: none;
    }
    a:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <h1>Privacy Policy for LinkRide</h1>

  <div class="meta-box">
    <p><strong>Effective Date:</strong> December 15, 2026</p>
    <p><strong>Application Name:</strong> LinkRide</p>
    <p><strong>Package Name:</strong> <code>com.gabrieltetteh.linkride</code></p>
    <p><strong>Developer:</strong> Gabriel Tetteh</p>
    <p><strong>Privacy Contact Email:</strong> <a href="mailto:[YOUR-SUPPORT-EMAIL@EXAMPLE.COM]">[YOUR-SUPPORT-EMAIL@EXAMPLE.COM]</a></p>
  </div>

  <p>This Privacy Policy describes how <strong>LinkRide</strong> ("we," "our," or "us") collects, uses, stores, shares, and protects user information when you use the LinkRide Android mobile application (package <code>com.gabrieltetteh.linkride</code>). By installing or using LinkRide, you agree to the practices described in this policy.</p>

  <h2>1. App Overview &amp; Scope</h2>
  <p>LinkRide is a third-party ride-hailing aggregator that helps passengers compare and launch ride requests across external ride-hailing platforms—including <strong>Bolt, Yango, Uber, and Shaxi</strong>—from a single interface. LinkRide connects passengers to these services via deep links and processes optional Mobile Money service fees through Paystack. LinkRide does not onboard, register, or manage drivers.</p>

  <h2>2. Exact Data Types Collected, Shared &amp; Purposes</h2>
  <p>In accordance with Google Play's Data Safety requirements, the table below lists every category of data collected or processed by LinkRide, whether it is shared with third parties, and the exact purpose for which it is used:</p>

  <table>
    <thead>
      <tr>
        <th>Data Category</th>
        <th>Specific Data Collected</th>
        <th>Shared With Third Parties</th>
        <th>Purpose of Collection &amp; Use</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Location</strong></td>
        <td>Approximate location and precise GPS location (collected only while using the app with your permission).</td>
        <td>Yes (Google Maps SDK; passed via deep link to your chosen ride provider).</td>
        <td><strong>App functionality:</strong> Determining your pickup point, displaying maps, calculating routes, and launching ride requests.</td>
      </tr>
      <tr>
        <td><strong>Personal Info</strong></td>
        <td>Name, email address, phone number, and user account ID.</td>
        <td>Yes (Firebase Authentication, Paystack).</td>
        <td><strong>Account management, App functionality, Fraud prevention &amp; security:</strong> Creating and authenticating user accounts, managing profiles, and sending service/payment receipts.</td>
      </tr>
      <tr>
        <td><strong>Financial / Payment Info</strong></td>
        <td>Mobile Money transaction references, payment status, and service fee records. (We do <em>not</em> collect or store card numbers or Mobile Money PINs.)</td>
        <td>Yes (Paystack).</td>
        <td><strong>App functionality, Fraud prevention &amp; security:</strong> Processing passenger Mobile Money service fees and verifying completed transactions.</td>
      </tr>
      <tr>
        <td><strong>App Activity</strong></td>
        <td>App interactions, search history (pickup/destination queries), and ride provider link selections.</td>
        <td>Yes (Firebase Analytics).</td>
        <td><strong>App functionality, Analytics:</strong> Improving route search responsiveness, understanding feature usage, and optimizing user navigation.</td>
      </tr>
      <tr>
        <td><strong>App Info &amp; Diagnostics</strong></td>
        <td>Crash logs, stack traces, diagnostics, and app performance metrics.</td>
        <td>Yes (Firebase Crashlytics / Analytics).</td>
        <td><strong>Analytics, App functionality:</strong> Detecting crashes, diagnosing bugs, and maintaining app stability.</td>
      </tr>
      <tr>
        <td><strong>Device or Other IDs</strong></td>
        <td>Android Advertising ID, Firebase Installation ID, and device model/OS version.</td>
        <td>Yes (Ad networks: Google AdMob, Start.io, Yango Ads; Firebase).</td>
        <td><strong>Advertising or marketing, Analytics, Fraud prevention:</strong> Serving native ads, measuring ad performance, and preventing invalid traffic.</td>
      </tr>
    </tbody>
  </table>

  <h2>3. Third-Party SDKs &amp; Service Providers</h2>
  <p>LinkRide integrates trusted third-party SDKs and service providers to deliver maps, authentication, payment processing, analytics, and advertising. Each provider processes data in accordance with its own privacy policy:</p>
  <ul>
    <li><strong>Google Firebase (Authentication, Firestore, Realtime Database, Analytics, Crashlytics):</strong> Used for user authentication, cloud data storage, crash diagnostics, and usage analytics. (<a href="https://firebase.google.com/support/privacy" target="_blank" rel="noopener noreferrer">Firebase Privacy Policy</a>)</li>
    <li><strong>Google Maps SDK:</strong> Used for map rendering, place autocomplete, and route distance/location resolution. (<a href="https://policies.google.com/privacy" target="_blank" rel="noopener noreferrer">Google Privacy Policy</a>)</li>
    <li><strong>Paystack:</strong> Used to securely process Mobile Money service fee payments from passengers. (<a href="https://paystack.com/privacy" target="_blank" rel="noopener noreferrer">Paystack Privacy Policy</a>)</li>
    <li><strong>Advertising Partners (Google AdMob, Start.io, Yango Ads):</strong> Used to display native advertisements within the app and measure ad delivery. (<a href="https://policies.google.com/technologies/ads" target="_blank" rel="noopener noreferrer">Google Ads Policy</a> | <a href="https://www.start.io/policy/privacy-policy/" target="_blank" rel="noopener noreferrer">Start.io Privacy Policy</a> | <a href="https://yandex.com/legal/confidential/" target="_blank" rel="noopener noreferrer">Yango / Yandex Privacy Policy</a>)</li>
    <li><strong>External Ride-Hailing Platforms (Bolt, Yango, Uber, Shaxi):</strong> When you select a ride option, LinkRide redirects you via deep link to the official third-party app or web page. Any personal or trip data you enter inside those external apps is governed by their respective privacy policies.</li>
  </ul>

  <h2>4. Data Security &amp; Encryption</h2>
  <p>We take the security of your personal information seriously:</p>
  <ul>
    <li><strong>Encryption in Transit:</strong> All user data transmitted between the LinkRide mobile app, our backend servers, Firebase, and Paystack is encrypted in transit using industry-standard <strong>HTTPS / TLS (Transport Layer Security)</strong>.</li>
    <li><strong>Access Controls:</strong> User data stored in Firebase is protected by authenticated security rules restricting access strictly to authorized user accounts.</li>
  </ul>

  <h2>5. Data Retention &amp; Permanent Account Deletion</h2>
  <p>We retain your account profile and transaction records only for as long as your account remains active or as required to provide our services and comply with legal/financial record-keeping obligations.</p>

  <h3>How to Permanently Delete Your Account and Data</h3>
  <p>You have the right to request permanent deletion of your LinkRide account and all associated personal data at any time using either method below:</p>
  <ol>
    <li><strong>In-App Deletion:</strong> Open the <strong>LinkRide</strong> app &rarr; go to <strong>Profile / Account Settings</strong> &rarr; tap <strong>Delete Account</strong> &rarr; confirm your request.</li>
    <li><strong>Email / Web Deletion Request:</strong> Send an email to <a href="mailto:[YOUR-SUPPORT-EMAIL@EXAMPLE.COM]">[YOUR-SUPPORT-EMAIL@EXAMPLE.COM]</a> with the subject line <strong>"LinkRide Account Deletion Request"</strong> and include the email address or phone number registered to your account.</li>
  </ol>
  <p><strong>Confirmation of Permanent Erasure:</strong> Once your request is verified, your user account, profile details, saved locations, and associated personal identifiers are <strong>permanently deleted</strong> from our active databases within <strong>7 business days</strong>—not merely deactivated. Any anonymized payment audit records required by law are stripped of personal account identifiers.</p>

  <h2>6. Children's Privacy</h2>
  <p>LinkRide is intended for users aged <strong>18 and older</strong>. We do not knowingly collect personal information from children under the age of 13 (or under 18). If you believe a minor has provided personal data through LinkRide, please contact us immediately at <a href="mailto:[YOUR-SUPPORT-EMAIL@EXAMPLE.COM]">[YOUR-SUPPORT-EMAIL@EXAMPLE.COM]</a> so we can permanently delete the information.</p>

  <h2>7. Changes to This Privacy Policy</h2>
  <p>We may update this Privacy Policy periodically to reflect app updates, new third-party integrations, or regulatory changes. Any updates will be posted directly on this page with an updated Effective Date.</p>

  <h2>8. Contact Us</h2>
  <p>If you have any questions, privacy concerns, or data requests regarding LinkRide (<code>com.gabrieltetteh.linkride</code>), contact:</p>
  <ul>
    <li><strong>Developer:</strong> Gabriel Tetteh</li>
    <li><strong>Email:</strong> <a href="mailto:[gabrieltetteh838@gmail.com]">[gabrieltetteh838@gmail.com]</a></li>
  </ul>

</body>
</html>
