# Somalibot
import os
import sys
import time
import logging
import telebot
from yt_dlp import YoutubeDL

# Habaynta Logging si loogu keydiyo khaladaadka GitHub standard
logging.basicConfig(
    level=logging.INFO,
        format='%(asctime)s - %(levelname)s - %(message)s',
            handlers=[logging.FileHandler("bot_errors.log"), logging.StreamHandler(sy>
            )

            # Token-kaaga rasmiga ah
            BOT_TOKEN = '8799792344:AAHRs7zXrIYLBla1lE7PaJcFMbXfxReaAUk'
            bot = telebot.TeleBot(BOT_TOKEN)

            print("[-] Nidaamka Caqliga Badan ee Jijiga Video Downloader waa diyaar...")

            # Fariinta soo dhaweynta marka la riixo /start
            @bot.message_handler(commands=['start', 'help'])
            def send_welcome(message):
                try:
                        magaca = message.from_user.first_name or "Macaamiil"
                                soo_dhaweyn = (
                                            f"ÿ **Ku soo dhawaaw Gudaha Bot-ka VIP-da ah, Mudane/Marwo {maga>
                                                        "Anigu waxaan ahay kaaliyahaaga gaarka ah ee soo dejiya muuqaalla>
                                                                    "sida **TikTok, Instagram, iyo Facebook**.\n\n"
                                                                                "✨ **Faa'iidooyinka Bot-kan:**\n"
                                                                                            "⚡ Xawaare aad u dheereeya.\n"
                                                                                                        "❌ Ma laha wax xayeysiis ah oo ku dhibaya.\n"
                                                                                                                    "ÿ Waa adeeg bilaash ah oo laguu diyaariyey 24/7.\n\n"
                                                                                                                                "ÿ *Fadlan ii soo dir link-ga muuqaalka aad rabto inaad soo degs>
                                                                                                                                        )
                                                                                                                                                bot.reply_to(message, soo_dhaweyn, parse_mode='Markdown')
                                                                                                                                                    except Exception as e:
                                                                                                                                                    python maan.py