
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Easy SMM Panel - Dashboard</title>
    <style>
        :root {
            --primary-blue: #2563eb;
            --bg-light: #f0f4f9;
            --card-bg: #ffffff;
            --text-dark: #1e293b;
            --text-muted: #64748b;
            --border-color: #cbd5e1;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: var(--bg-light);
            color: var(--text-dark);
            margin: 0;
            padding: 10px;
        }

        .panel-container {
            max-width: 480px;
            margin: 0 auto;
            background: var(--card-bg);
            border-radius: 16px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            padding: 15px;
        }

        /* Top Header Brand */
        .brand-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding-bottom: 15px;
            border-bottom: 1px solid var(--border-color);
        }
        .brand-logo {
            display: flex;
            align-items: center;
            font-weight: 800;
            font-size: 20px;
            color: #0f172a;
        }
        .brand-logo span {
            color: var(--primary-blue);
        }

        /* User Status Grid */
        .status-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin: 15px 0;
        }
        .status-card {
            border: 2px solid var(--primary-blue);
            border-radius: 12px;
            padding: 12px;
            background: #fff;
        }
        .status-val {
            font-size: 18px;
            font-weight: 700;
            margin-bottom: 2px;
        }
        .status-lbl {
            font-size: 11px;
            text-transform: uppercase;
            color: var(--text-muted);
            letter-spacing: 0.5px;
        }

        /* Platform Tabs */
        .platform-tabs {
            display: flex;
            gap: 8px;
            overflow-x: auto;
            padding-bottom: 10px;
            margin-bottom: 15px;
        }
        .tab-btn {
            background: #e2e8f0;
            border: none;
            padding: 10px 14px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            white-space: nowrap;
        }
        .tab-btn.active {
            background: var(--primary-blue);
            color: white;
        }

        /* Form Styling */
        .form-group {
            margin-bottom: 15px;
            text-align: left;
        }
        label {
            display: block;
            font-weight: 700;
            font-size: 14px;
            margin-bottom: 6px;
        }
        select, input {
            width: 100%;
            padding: 12px;
            border: 1px solid var(--border-color);
            background-color: #f8fafc;
            border-radius: 8px;
            box-sizing: border-box;
            font-size: 14px;
            color: var(--text-dark);
        }

        /* Description Box */
        .desc-box {
            background-color: #f0f7ff;
            border: 1px solid #bae6fd;
            border-radius: 8px;
            padding: 12px;
            font-size: 13px;
            color: #0369a1;
            line-height: 1.5;
            margin-bottom: 15px;
        }

        /* Submit Button */
        .submit-btn {
            background-color: var(--primary-blue);
            color: white;
            width: 100%;
            border: none;
            padding: 14px;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.2s;
        }
        .submit-btn:hover {
            background-color: #1d4ed8;
        }

        /* QR Payment Section */
        .pay-modal {
            display: none;
            margin-top: 20px;
            background: #f8fafc;
            border: 2px dashed var(--primary-blue);
            border-radius: 12px;
            padding: 20px;
            text-align: center;
        }
        .qr-image {
            width: 220px;
            height: 220px;
            margin: 15px auto;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            display: block;
        }
        .upi-highlight {
            background: #1e293b;
            color: #00ffcc;
            padding: 10px;
            border-radius: 6px;
            font-family: monospace;
            font-size: 15px;
            font-weight: bold;
            display: inline-block;
            margin: 10px 0;
            letter-spacing: 0.5px;
        }
    </style>
</head>
<body>

<div class="panel-container">
    
    <div class="brand-header">
        <div class="brand-logo">⚡ Easy<span>SmmPanel</span></div>
        <div style="font-size: 20px; cursor: pointer;">☰</div>
    </div>

    <div class="status-grid">
        <div class="status-card">
            <div class="status-val">cutcup769</div>
            <div class="status-lbl">Your Username</div>
        </div>
        <div class="status-card">
            <div class="status-val">₹0.1198</div>
            <div class="status-lbl">Your Balance</div>
        </div>
    </div>

    <div class="platform-tabs">
        <button class="tab-btn active">📸 Instagram</button>
        <button class="tab-btn">✈️ Telegram</button>
        <button class="tab-btn">🎥 YouTube</button>
    </div>

    <div class="form-group">
        <label>Category</label>
        <select>
            <option>📸 Instagram Followers [100% Original Profile Quality]</option>
        </select>
    </div>

    <div class="form-group">
        <label>Service</label>
        <select>
            <option>641 - Instagram Followers [Speed: Super Fast, Non-Drop]</option>
        </select>
    </div>

    <div class="desc-box">
        <strong>⚠️ Please Read the Description</strong><br>
        • Start Time: 0-10 Minutes<br>
        • Speed: 100K Day Delivery 🚀<br>
        • Refill Policy: Non-Drop Safe Guarantee
    </div>

    <div class="form-group">
        <label>Link</label>
        <input type="text" placeholder="Enter Instagram Username or Link">
    </div>

    <div class="form-group">
        <label>Quantity</label>
        <input type="number" id="qtyInput" placeholder="Min: 100 - Max: 10000" min="100" max="10000">
    </div>

    <div class="form-group">
        <label>Charge</label>
        <input type="text" id="chargeInput" value="₹0" readonly style="font-weight: bold; color: var(--primary-blue); background-color: #e2e8f0;">
    </div>

    <button class="submit-btn" onclick="showPaymentGate()">Submit Order</button>

    <div class="pay-modal" id="payGate">
        <h3 style="margin: 0 0 10px 0; color: #0f172a;">Scan QR to Pay</h3>
        <p style="font-size: 13px; color: var(--text-muted); margin: 0;">Please complete the payment for your order.</p>
        
        <img src="https://api.qrserver.com/v1/create-qr-code/?size=220x220&data=upi://pay?pa=9239478497@fam&pn=SMM%20Panel" alt="Payment QR Code" class="qr-image">
        
        <p style="font-size: 14px; margin: 15px 0 5px 0; font-weight: bold; color: #0f172a;">OR Pay via UPI ID:</p>
        <div class="upi-highlight">9239478497@fam</div>
        
        <p style="font-size: 12px; color: #ef4444; font-weight: 600; margin-top: 15px;">📌 Note: Payment करने के बाद screenshot जरूर भेजें ताकि order confirm हो सके।</p>
    </div>

</div>

<script>
    const qtyField = document.getElementById('qtyInput');
    const chargeField = document.getElementById('chargeInput');
    
    // Rate setup: 1k = ₹75 (₹0.075 per follower)
    const ratePerUnit = 0.075;

    qtyField.addEventListener('input', () => {
        const count = parseInt(qtyField.value) || 0;
        const totalCost = count * ratePerUnit;
        chargeField.value = '₹' + totalCost.toFixed(2);
    });

    function showPaymentGate() {
        const amount = parseInt(qtyField.value) || 0;
        if(amount >= 100) {
            document.getElementById('payGate').style.display = 'block';
            // Smooth scroll to QR code view
            document.getElementById('payGate').scrollIntoView({ behavior: 'smooth' });
        } else {
            alert('कृपया कम से कम 100 Quantity दर्ज करें!');
        }
    }
</script>

</body>
</html>
