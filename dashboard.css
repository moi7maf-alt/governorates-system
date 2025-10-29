const governoratesData = [
    {
        name: "العاصمة",
        score: 78.2,
        classification: "أولوية قصوى",
        health: 85.5,
        education: 72.3,
        unemployment: 23.0,
        agriculture: 65.4,
        infrastructure: 45.2
    },
    {
        name: "معان", 
        score: 76.8,
        classification: "أولوية قصوى",
        health: 82.1,
        education: 68.7,
        unemployment: 21.3,
        agriculture: 58.9,
        infrastructure: 42.7
    },
    {
        name: "المفرق",
        score: 71.5,
        classification: "عليّة",
        health: 78.3,
        education: 65.4,
        unemployment: 19.7,
        agriculture: 62.1,
        infrastructure: 48.3
    },
    {
        name: "الطفيلة",
        score: 68.9,
        classification: "عليّة", 
        health: 72.6,
        education: 61.8,
        unemployment: 20.8,
        agriculture: 55.7,
        infrastructure: 51.4
    },
    {
        name: "العقبة",
        score: 65.3,
        classification: "عليّة",
        health: 69.4,
        education: 59.2,
        unemployment: 17.1,
        agriculture: 53.2,
        infrastructure: 49.8
    },
    {
        name: "جرش",
        score: 62.7,
        classification: "عليّة",
        health: 64.8,
        education: 56.7,
        unemployment: 19.0,
        agriculture: 57.3,
        infrastructure: 52.1
    },
    {
        name: "الكرك",
        score: 58.4,
        classification: "متوسطة",
        health: 59.2,
        education: 52.4,
        unemployment: 16.3,
        agriculture: 61.8,
        infrastructure: 54.7
    },
    {
        name: "مادبا",
        score: 52.9,
        classification: "متوسطة",
        health: 55.7,
        education: 48.9,
        unemployment: 17.6,
        agriculture: 52.4,
        infrastructure: 51.3
    },
    {
        name: "الزرقاء",
        score: 48.6,
        classification: "متوسطة",
        health: 51.3,
        education: 45.2,
        unemployment: 19.3,
        agriculture: 48.7,
        infrastructure: 56.4
    },
    {
        name: "البلقاء",
        score: 45.2,
        classification: "أولوية تنموية عالية",
        health: 47.8,
        education: 42.6,
        unemployment: 15.9,
        agriculture: 43.5,
        infrastructure: 58.9
    },
    {
        name: "إربد",
        score: 41.8,
        classification: "أولوية تنموية عالية",
        health: 43.2,
        education: 39.7,
        unemployment: 20.3,
        agriculture: 46.8,
        infrastructure: 52.7
    },
    {
        name: "عجلون",
        score: 38.5,
        classification: "أولوية تنموية عالية",
        health: 40.1,
        education: 36.4,
        unemployment: 16.0,
        agriculture: 41.2,
        infrastructure: 61.3
    }
];

document.addEventListener('DOMContentLoaded', function() {
    populateTable();
    initializeCharts();
    setupEventListeners();
});

function populateTable() {
    const tableBody = document.querySelector('#governoratesTable tbody');
    tableBody.innerHTML = '';

    governoratesData.forEach(gov => {
        const row = document.createElement('tr');
        row.innerHTML = `
            <td>${gov.name}</td>
            <td>
                <span class="classification-badge ${getClassificationClass(gov.classification)}">
                    ${gov.classification}
                </span>
            </td>
            <td>${gov.score}</td>
            <td>${gov.health}</td>
            <td>${gov.education}</td>
            <td>${gov.unemployment}%</td>
            <td>
                <button class="btn-sm" onclick="showDetails('${gov.name}')">
                    التفاصيل
                </button>
            </td>
        `;
        tableBody.appendChild(row);
    });
}

function getClassificationClass(classification) {
    const classes = {
        "أولوية قصوى": "critical",
        "عليّة": "high",
        "متوسطة": "medium",
        "أولوية تنموية عالية": "critical"
    };
    return classes[classification] || 'medium';
}

function initializeCharts() {
    const radarCtx = document.getElementById('radarChart').getContext('2d');
    
    if (radarCtx) {
        new Chart(radarCtx, {
            type: 'radar',
            data: {
                labels: ['الصحة', 'التعليم', 'مكافحة البطالة', 'الزراعة', 'البنية التحتية'],
                datasets: [
                    {
                        label: 'العاصمة (أعلى أداء)',
                        data: [85.5, 72.3, 77.0, 65.4, 45.2],
                        borderColor: '#dc3545',
                        backgroundColor: 'rgba(220, 53, 69, 0.2)',
                        borderWidth: 2
                    },
                    {
                        label: 'عجلون (أدنى أداء)',
                        data: [40.1, 36.4, 84.0, 41.2, 61.3],
                        borderColor: '#ffc107',
                        backgroundColor: 'rgba(255, 193, 7, 0.2)',
                        borderWidth: 2
                    },
                    {
                        label: 'المتوسط العام',
                        data: [62.3, 55.8, 82.7, 52.8, 52.1],
                        borderColor: '#17a2b8',
                        backgroundColor: 'rgba(23, 162, 184, 0.2)',
                        borderWidth: 2,
                        borderDash: [5, 5]
                    }
                ]
            },
            options: {
                responsive: true,
                plugins: {
                    title: {
                        display: true,
                        text: 'مقارنة أداء المحافظات',
                        font: {
                            size: 16
                        }
                    },
                    legend: {
                        position: 'top',
                    }
                },
                scales: {
                    r: {
                        angleLines: {
                            display: true
                        },
                        suggestedMin: 0,
                        suggestedMax: 100
                    }
                }
            }
        });
    }
}

function setupEventListeners() {
    document.querySelectorAll('.map-item').forEach(item => {
        item.addEventListener('click', function() {
            const govName = this.getAttribute('data-gov');
            showDetails(govName);
        });
    });
}

function showDetails(governorateName) {
    const gov = governoratesData.find(g => g.name === governorateName);
    if (!gov) return;

    const message = `
📊 **${gov.name}**

🔢 المؤشر التنموي: ${gov.score}
🏥 الصحة: ${gov.health}
📚 التعليم: ${gov.education}  
💼 البطالة: ${gov.unemployment}%
🌾 الزراعة: ${gov.agriculture}
🏗️ البنية التحتية: ${gov.infrastructure}

💡 **التوصية:**
${getRecommendation(gov)}
    `;

    alert(message);
}

function getRecommendation(governorate) {
    if (governorate.classification === "أولوية قصوى") {
        return "تحتاج لخطة طوارئ تشمل خلق فرص عمل وتحسين جودة الخدمات الأساسية";
    } else if (governorate.classification === "أولوية تنموية عالية") {
        return "استثمار في البنية التحتية التعليمية والتدريب المهني مع برامج تشغيل عاجلة";
    } else if (governorate.classification === "عليّة") {
        return "تحسينات مستهدفة في القطاعات الأضعف أداء مع تعزيز نقاط القوة";
    } else {
        return "تحسينات تدريجية مع التركيز على الاستدامة التنموية";
    }
}

function generateReport() {
    const criticalGovs = governoratesData.filter(g => g.classification === "أولوية قصوى");
    const highPriorityGovs = governoratesData.filter(g => 
        g.classification === "أولوية قصوى" || 
        g.classification === "أولوية تنموية عالية"
    );
    
    const report = `
📋 **تقرير أداء تنموي - ${new Date().toLocaleDateString('ar-EG')}**

🚨 المحافظات ذات الأولوية القصوى: ${criticalGovs.length}
📊 المحافظات التي تحتاج تدخلاً: ${highPriorityGovs.length}
💰 الموارد المطلوبة: ${calculateRequiredBudget(highPriorityGovs)}

🔥 التحديات الرئيسية:
${getMainChallenges()}

💎 الفرص المتاحة:
${getMainOpportunities()}

🎯 التوصيات الاستراتيجية:
1. إعادة توجيه الاستثمارات حسب الأولويات
2. برامج طوارئ للمحافظات الحمراء
3. شراكات استراتيجية مع القطاع الخاص
4. نظام متابعة شهري لقياس الأثر
    `;

    const newWindow = window.open('', '_blank');
    newWindow.document.write(`
        <html dir="rtl">
        <head>
            <title>تقرير التصنيف التنموي</title>
            <style>
                body { 
                    font-family: Tahoma, Arial, sans-serif; 
                    padding: 40px; 
                    line-height: 1.8;
                    background: #f5f5f5;
                }
                .report-container {
                    background: white;
                    padding: 40px;
                    border-radius: 10px;
                    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
                    max-width: 800px;
                    margin: 0 auto;
                }
                pre {
                    white-space: pre-wrap;
                    font-size: 16px;
                    font-family: inherit;
                }
                .print-btn {
                    padding: 12px 25px;
                    background: #007bff;
                    color: white;
                    border: none;
                    border-radius: 6px;
                    cursor: pointer;
                    font-size: 16px;
                    margin: 20px 0;
                }
                .print-btn:hover {
                    background: #0056b3;
                }
            </style>
        </head>
        <body>
            <div class="report-container">
                <pre>${report}</pre>
                <button class="print-btn" onclick="window.print()">🖨️ طباعة التقرير</button>
            </div>
        </body>
        </html>
    `);
}

function calculateRequiredBudget(governorates) {
    return (governorates.length * 2.5).toFixed(1) + " مليون دينار";
}

function getMainChallenges() {
    return `• البطالة في العاصمة (23%)
• ضعف التعليم في عجلون (36.4)
• محدودية الخدمات الصحية في المحافظات النائية
• الفجوة التنموية بين المحافظات تصل إلى 40 نقطة`;
}

function getMainOpportunities() {
    return `• البنية التحتية في الزرقاء (56.4)
• الموقع الاستراتيجي لمحافظة معان
• القطاع الزراعي في المفرق (62.1)
• إمكانية نقل الخبرات من المحافظات المتقدمة`;
}