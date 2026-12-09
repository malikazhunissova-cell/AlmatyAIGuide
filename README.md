# AlmatyAIGuide
AI-powered city guide for Almaty, Kazakhstan.

from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import (
    Application,
    CommandHandler,
    CallbackQueryHandler,
    ContextTypes
)

from database import get_recommendations, format_recommendations


# Telegram Bot Token
# Нақты токенді GitHub-қа жариялама!
TOKEN = "YOUR_BOT_TOKEN_HERE"


# /start командасы
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):

    context.user_data.clear()

    keyboard = [
        [
            InlineKeyboardButton("🏔 Табиғат", callback_data="interest_nature"),
            InlineKeyboardButton("🏛 Тарих", callback_data="interest_history")
        ],
        [
            InlineKeyboardButton("🍴 Гастрономия", callback_data="interest_food"),
            InlineKeyboardButton("📸 Фото", callback_data="interest_photo")
        ],
        [
            InlineKeyboardButton("👨‍👩‍👧 Отбасымен", callback_data="interest_family"),
            InlineKeyboardButton("🎒 Белсенді демалыс", callback_data="interest_active")
        ]
    ]

    await update.message.reply_text(
        "👋 Сәлем!\n\n"
        "Мен — Almaty AI Guide 🏔️\n\n"
        "Сізге жеке ұсыныстар дайындау үшін бірнеше сұрақ қоямын.\n\n"
        "1️⃣ Алдымен қызығушылығыңызды таңдаңыз:",
        reply_markup=InlineKeyboardMarkup(keyboard)
    )


# Батырмаларды өңдеу
async def button_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):

    query = update.callback_query
    await query.answer()

    data = query.data

    # 1. Қызығушылықты таңдау
    if data.startswith("interest_"):

        interest = data.replace("interest_", "")
        context.user_data["interest"] = interest

        keyboard = [
            [
                InlineKeyboardButton("⏱ 2 сағат", callback_data="time_2"),
                InlineKeyboardButton("⏱ 4 сағат", callback_data="time_4")
            ],
            [
                InlineKeyboardButton("☀️ 1 күн", callback_data="time_1day"),
                InlineKeyboardButton("🌙 2 күн", callback_data="time_2day")
            ]
        ]

        await query.edit_message_text(
            "2️⃣ Алматыда қанша уақытыңыз бар?",
            reply_markup=InlineKeyboardMarkup(keyboard)
        )

    # 2. Уақытты таңдау
    elif data.startswith("time_"):

        time = data.replace("time_", "")
        context.user_data["time"] = time

        keyboard = [
            [
                InlineKeyboardButton("💰 5 000 ₸ дейін", callback_data="budget_5000"),
                InlineKeyboardButton("💰 10 000 ₸ дейін", callback_data="budget_10000")
            ],
            [
                InlineKeyboardButton("💰 20 000 ₸ дейін", callback_data="budget_20000"),
                InlineKeyboardButton("💳 Шектеусіз", callback_data="budget_unlimited")
            ]
        ]

        await query.edit_message_text(
            "3️⃣ Саяхатқа қанша бюджет жоспарладыңыз?",
            reply_markup=InlineKeyboardMarkup(keyboard)
        )

    # 3. Бюджетті таңдау
    elif data.startswith("budget_"):

        budget = data.replace("budget_", "")
        context.user_data["budget"] = budget

        keyboard = [
            [
                InlineKeyboardButton("🚶 Жаяу", callback_data="transport_walk"),
                InlineKeyboardButton("🚌 Қоғамдық көлік", callback_data="transport_bus")
            ],
            [
                InlineKeyboardButton("🚕 Такси", callback_data="transport_taxi"),
                InlineKeyboardButton("🚗 Автокөлік", callback_data="transport_car")
            ]
        ]

        await query.edit_message_text(
            "4️⃣ Алматыда қалай қозғаласыз?",
            reply_markup=InlineKeyboardMarkup(keyboard)
        )

    # 4. Көлік түрін таңдау және орындарды ұсыну
    elif data.startswith("transport_"):

        transport = data.replace("transport_", "")
        context.user_data["transport"] = transport

        time_values = {
            "2": 120,
            "4": 240,
            "1day": 480,
            "2day": 960
        }

        budget_values = {
            "5000": 5000,
            "10000": 10000,
            "20000": 20000,
            "unlimited": 1000000
        }

        interest = context.user_data["interest"]
        time = context.user_data["time"]
        budget = context.user_data["budget"]

        available_minutes = time_values[time]
        budget_kzt = budget_values[budget]

        await query.edit_message_text(
            "🔎 Сізге қолайлы орындарды іздеп жатырмын..."
        )

        try:
            places = get_recommendations(
                interest=interest,
                available_minutes=available_minutes,
                budget_kzt=budget_kzt,
                transport=transport,
                limit=3
            )

            route = format_recommendations(
                places,
                transport=transport
            )

            await query.edit_message_text(
                route if route else "Өкінішке қарай, сәйкес орындар табылмады."
            )

        except Exception as e:
            print("Деректер базасының қатесі:", e)

            await query.edit_message_text(
                "Кешіріңіз, ұсыныстарды іздеу кезінде қате пайда болды."
            )


# Ботты іске қосу
def main():

    app = Application.builder().token(TOKEN).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(CallbackQueryHandler(button_handler))

    print("Almaty AI Guide іске қосылды...")

    app.run_polling()


if __name__ == "__main__":
    main()
