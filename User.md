# Save this code as 'generate_profile.py'
import matplotlib.pyplot as plt
from matplotlib.patches import FancyBboxPatch, Circle
from PIL import Image, ImageDraw, ImageFont
import io

def generate_hermes_profile():
    # 1. PROFILE DATA (YOUR INFORMATION)
    data = {
        "user_name": "Jing-Yin (靜吟)",
        "major": "大二 資訊系學生",
        "current_mission": "8/16 TOEIC L&R 官方考試",
        "target": "多益綠色證書 (目標分数 600+)",
        "plan_duration": "黃金 6 週高效衝刺計畫",
        "weaknesses": ["商務字彙不足", "文法基礎需複習", "長篇閱讀時間不夠"],
        "accent_color": "#1DB954" # A "green certificate" accent color
    }

    # 2. CREATE A BEAUTIFUL MATPLOTLIB FIGURE
    # Set up dark theme colors inspired by image_0.png
    plt.style.use('dark_background')
    fig, ax = plt.figure(figsize=(10, 6), facecolor='#10141A'), plt.gca()
    ax.set_facecolor('#10141A')
    
    # Define Layout and Styling
    colors = {
        'bg': '#10141A',
        'panel_bg': '#1E2530',
        'text': '#EAEAEA',
        'sub_text': '#AAAAAA',
        'accent': data['accent_color'],
        'weak_box': '#FF4B4B' # Reddish accent for weaknesses
    }

    # Hide Axis Lines
    plt.axis('off')

    # Main Card Rounded Background Patch
    p_main = FancyBboxPatch((0.02, 0.05), 0.96, 0.9, boxstyle="round,pad=0.03", 
                            ec="#2E3A4A", fc=colors['panel_bg'], zorder=1)
    ax.add_patch(p_main)

    # 3. ADD CONTENT

    # PROJECT LOGO/HEADER (Left)
    plt.text(0.08, 0.88, "HERMES AGENT PROJECT", fontsize=16, fontweight='bold', color=colors['text'], ha='left', va='center', fontfamily='sans-serif')
    plt.text(0.08, 0.83, "USER PROFILE", fontsize=12, color=colors['sub_text'], ha='left', va='center', fontfamily='sans-serif')
    
    # A decorative logo icon (Winged helmet / Gear / Student)
    circle = Circle((0.08, 0.72), 0.06, color=colors['accent'], fill=True, zorder=2)
    ax.add_patch(circle)
    plt.text(0.08, 0.72, "🎓", fontsize=30, ha='center', va='center', color='#FFFFFF', zorder=3)

    # USER IDENTIFICATION
    plt.text(0.20, 0.74, data['user_name'], fontsize=22, fontweight='bold', color=colors['accent'], ha='left', va='center', fontfamily='sans-serif')
    plt.text(0.20, 0.69, data['major'], fontsize=14, color=colors['sub_text'], ha='left', va='center', fontfamily='sans-serif')

    # SEPARATOR
    ax.plot([0.05, 0.95], [0.63, 0.63], color='#2E3A4A', linewidth=1)

    # Panels on the Right
    right_x = 0.55
    y_start = 0.55
    panel_w = 0.40
    panel_h = 0.18

    # PANEL 1: MISSION
    plt.text(right_x, y_start, "CURRENT MISSION", fontsize=16, fontweight='bold', color=colors['text'], ha='left', fontfamily='sans-serif')
    plt.text(right_x, y_start - 0.04, data['current_mission'], fontsize=12, color=colors['sub_text'], ha='left', fontfamily='sans-serif')
    plt.text(right_x, y_start - 0.08, data['target'], fontsize=14, color=colors['accent'], fontweight='bold', ha='left', fontfamily='sans-serif')

    # PANEL 2: TIMELINE SUMMARY
    y_start2 = 0.35
    plt.text(right_x, y_start2, "SUMMER PLAN (GOLDEN 6 WEEKS)", fontsize=16, fontweight='bold', color=colors['text'], ha='left', fontfamily='sans-serif')
    
    # Draw simple timeline (similar to image_0.png idea)
    timeline_y = y_start2 - 0.07
    ax.plot([right_x + 0.02, right_x + 0.38], [timeline_y, timeline_y], color='#2E3A4A', linewidth=2, zorder=2)
    ax.scatter([right_x + 0.02, right_x + 0.20, right_x + 0.38], [timeline_y, timeline_y, timeline_y], color=colors['accent'], s=60, zorder=3)
    plt.text(right_x + 0.02, timeline_y - 0.04, "W1-4 Skills", fontsize=10, color=colors['sub_text'], ha='center', fontfamily='sans-serif')
    plt.text(right_x + 0.20, timeline_y - 0.04, "W5 Mocks", fontsize=10, color=colors['sub_text'], ha='center', fontfamily='sans-serif')
    plt.text(right_x + 0.38, timeline_y - 0.04, "W6 Final", fontsize=10, color=colors['sub_text'], ha='center', fontfamily='sans-serif')

    # PANEL 3: WEAKNESSES (Icons, Dark boxes)
    left_x2 = 0.05
    y_start3 = 0.40
    plt.text(left_x2, y_start3, "WEAKNESSES", fontsize=16, fontweight='bold', color=colors['text'], ha='left', fontfamily='sans-serif')
    
    # Weakness Items with custom spacing
    weak_y = y_start3 - 0.07
    for i, weakness in enumerate(data['weaknesses']):
        # Weakness rounded box background
        box_x = left_x2 + (i * 0.16)
        p_weak = FancyBboxPatch((box_x, weak_y - 0.06), 0.13, 0.13, boxstyle="round,pad=0.01", 
                                ec="#2E3A4A", fc="#1A1F26", zorder=2)
        ax.add_patch(p_weak)
        
        # Icon (Using Unicode or placeholder emoji)
        icon = ["📖", "✍️", "⏱️"][i]
        plt.text(box_x + 0.065, weak_y, icon, fontsize=24, ha='center', va='center', zorder=3)
        plt.text(box_x + 0.065, weak_y - 0.08, weakness, fontsize=10, ha='center', va='center', color=colors['sub_text'], fontfamily='sans-serif', zorder=3)

    # 4. Save the Final Card
    output_filename = 'user_profile_card.png'
    plt.tight_layout()
    plt.savefig(output_filename, dpi=150, bbox_inches='tight', pad_inches=0, facecolor=colors['bg'])
    print(f"Successfully generated beautiful profile card: {output_filename}")
    # Optional: Display the result if environment allows
    # plt.show()

if __name__ == "__main__":
    generate_hermes_profile()
