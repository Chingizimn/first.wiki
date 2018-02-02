#ifndef MAINWINDOW_H
#define MAINWINDOW_H

#include <QMainWindow>
#include <QDialog>
#include <QLabel>
#include <QLineEdit>
#include <QCheckBox>
#include <QPushButton>
#include <QHBoxLayout>
#include <QVBoxLayout>
#include <QWidget>
#include <QMessageBox>

class my : public QDialog
{
    Q_OBJECT

public:
    my(QWidget *parent=0);
private:
    QLabel *lbl;
    QLineEdit *edit;
    QLineEdit *edit2;
    QCheckBox *check1;
    QCheckBox *check2;
    QPushButton *ok;
    QPushButton *close;

private slots:
    void okClicked();
    void TextChanged(QString str);
signals:
    void Register(QString str);
    void Invers(QString str);
    void Simple(QString str);
};

class str :public QObject
{
    Q_OBJECT
};

#endif // MAINWINDOW_H
//---------------------------------------------------------
#include "mainwindow.h"
#include <QApplication>


int main(int argc, char *argv[])
{
    QApplication a(argc, argv);

    my *win = new my();
    win->show();

    str *n = new str;

    QObject::connect(win, SIGNAL(Simple(QString)),n,SLOT(Simple(QString)));
    QObject::connect(win, SIGNAL(Invers(QString)),n,SLOT(Inversia(QString)));

    return a.exec();
}
//------------------------------------------------------------------------------------
#include "mainwindow.h"
#include "ui_mainwindow.h"
#include <QMessageBox>

my::my(QWidget *parent) : QDialog(parent)
{
    lbl = new QLabel("Enter");
    edit = new QLineEdit;
    edit2 = new QLineEdit;

    check1 = new QCheckBox("invers1");
    check2 = new QCheckBox("invers2");

    ok = new QPushButton("ok");
    ok->setDefault(true);
    close = new QPushButton("close");

    QHBoxLayout *layout = new QHBoxLayout;
    layout->addWidget(lbl);
    layout->addWidget(edit);
    layout->addWidget(edit2);

    QVBoxLayout *right = new QVBoxLayout;
    right->addLayout(layout);
    right->addWidget(check1);
    right->addWidget(check2);

    QVBoxLayout *left = new QVBoxLayout;
    left->addWidget(ok);
    left->addWidget(close);

    QHBoxLayout *central = new QHBoxLayout;
    central->addLayout(right);
    central->addLayout(left);

    connect(edit,SIGNAL(TextChanged(QString)),this,SLOT(TextChanged(QString)));
    connect(edit2,SIGNAL(TextChanged(QString)),this,SLOT(TextChanged(QString)));
    connect(close,SIGNAL(clicked()),this,SLOT(close()));
    connect(ok,SIGNAL(clicked()),this,SLOT(okClicked()));

    setLayout(central);
    setWindowTitle("task2");
}

void my::TextChanged(QString str)
{
    ok->setEnabled(!str.isEmpty());
}

void my::okClicked()
{

    if(check2->isChecked() && check1->isChecked())
    {
            QString str2 = edit->text() + edit2->text();
            QString result2 = str2;
            for(int i=str2.size()-1, j=0; i >= 0; i--, j++)
            {
                result2[j]=str2[i];

            }

            QMessageBox msg;
            msg.setText(result2);
            msg.exec();


    }
}
