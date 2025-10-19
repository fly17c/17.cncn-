def gradient_maple(theta, progress=0.7):
    """带渐变效果的枫叶"""
    r = maple_leaf(theta)
    
    # 转换为笛卡尔坐标
    x = r * np.cos(theta)
    y = r * np.sin(theta)
    
    # 创建渐变颜色：从黄到红
    hue = progress * 0.1 + (1 - progress) * 0.2  # 0.1红, 0.2黄
    colors = []
    for point in zip(x, y):
        # 模拟光照效果：边缘更亮
        dist = np.sqrt(point[0]**2 + point[1]**2)
        light = 0.7 + 0.3 * (1 - dist/max(r))
        
        # HSV转RGB（简化版）
        if hue < 0.2:  # 黄色调
            r_val = 1
            g_val = 0.5 + 0.5 * (0.2 - hue)/0.1
            b_val = 0.1
        else:  # 红色调
            r_val = 1
            g_val = 0.2 * (hue - 0.2)/0.8
            b_val = 0.1
            
        colors.append((
            min(1, r_val * light),
            min(1, g_val * light),
            min(1, b_val * light)
        ))
    
    return x, y, colors

# 绘制渐变枫叶
plt.figure(figsize=(8, 8))
x, y, colors = gradient_maple(theta, progress=0.6)  # 60%变红
for i in range(len(x)-1):
    plt.plot([x[i], x[i+1]], [y[i], y[i+1]], 
             color=colors[i], linewidth=2)
plt.fill(x, y, color='#FFEB3B', alpha=0.3)  # 黄色底色
plt.axis('equal')
plt.title('渐变色彩的枫叶', fontsize=14)
plt.show()
