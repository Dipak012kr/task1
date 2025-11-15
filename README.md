
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Reactive Calculator</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: linear-gradient(135deg, #d0eaff, #f8f8f8);
            font-family: Arial, sans-serif;
            margin: 0;
        }

        .calculator {
            width: 320px;
            background: #ffffff;
            padding: 20px;
            border-radius: 20px;
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
            transition: 0.3s ease;
        }

        .calculator:hover {
            transform: scale(1.03);
        }

        #display {
            width: 100%;
            height: 60px;
            font-size: 28px;
            text-align: right;
            padding: 12px;
            border: none;
            background: #eef3f7;
            border-radius: 12px;
            margin-bottom: 18px;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
        }

        button {
            padding: 18px;
            font-size: 18px;
            border: none;
            border-radius: 12px;
            background: #dfe6eb;
            cursor: pointer;
            transition: 0.2s ease;
        }

        button:hover {
            background: #cbd5dd;
            transform: scale(1.08);
        }

        button:active {
            transform: scale(0.96);
        }

        .operator {
            background: #ffa726;
            color: #fff;
        }

        .equal {
            background: #29b6f6;
            color: #fff;
            grid-column: span 2;
        }

        .clear {
            background: #ef5350;
            color: white;
        }
    </style>
</head>
<body>
    <div class="calculator">
        <input type="text" id="display" disabled />
        <div class="buttons" id="buttons-container">
            <button class="clear" data-value="C">C</button>
            <button data-value="%">%</button>
            <button class="operator" data-value="/">/</button>
            <button class="operator" data-value="*">*</button>

            <button data-value="7">7</button>
            <button data-value="8">8</button>
            <button data-value="9">9</button>
            <button class="operator" data-value="-">-</button>

            <button data-value="4">4</button>
            <button data-value="5">5</button>
            <button data-value="6">6</button>
            <button class="operator" data-value="+">+</button>

            <button data-value="1">1</button>
            <button data-value="2">2</button>
            <button data-value="3">3</button>
            <button class="equal" data-value="=">=</button>

            <button data-value="0">0</button>
            <button data-value=".">.</button>
        </div>
    </div>

    <script>
        const display = document.getElementById("display");
        const buttons = document.getElementById("buttons-container");

        buttons.addEventListener("click", (e) => {
            if (!e.target.dataset.value) return;
            const value = e.target.dataset.value;

            if (value === "C") {
                display.value = "";
                return;
            }
            if (value === "=") {
                try {
                    display.value = eval(display.value);
                } catch {
                    display.value = "Error";
                }
                return;
            }

            display.value += value;
        });

        // Keyboard Support
        document.addEventListener("keydown", (e) => {
            const allowed = "0123456789+-*/.%";

            if (allowed.includes(e.key)) {
                display.value += e.key;
            } else if (e.key === "Enter") {
                try {
                    display.value = eval(display.value);
                } catch {
                    display.value = "Error";
                }
            } else if (e.key === "Backspace") {
                display.value = display.value.slice(0, -1);
            }
        });
    </script>
</body>
</html>
